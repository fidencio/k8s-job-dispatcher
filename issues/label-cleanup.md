# Cleanup retains the shared state label when it uses the instance-label prefix

This is **not being reported as a P0 for the observed deployment**: the short-lived cleanup Job completed its host-file cleanup, and no live GPU workload disruption was observed. However, the remaining state label misrepresents the result of cleanup and should be addressed for reliable adoption by consumers that use the dispatcher's labels as provisioning state.

## What happened

With k8s-job-dispatcher v0.4.0, uninstalling kata-device-provisioner succeeded and removed the provisioner's boot-configuration files, but left its shared state label on the node:

```text
kata-device-provisioner.katacontainers.io/rtx6000-c7aef235-state=on
```

The dispatcher was configured with an instance marker under the same prefix:

```text
--instance-label-prefix=kata-device-provisioner.katacontainers.io
--multi-install-suffix=rtx6000
--node-label-key=kata-device-provisioner.katacontainers.io/rtx6000-c7aef235-state
--remove-node-label
```

Before cleanup, the node had both labels:

```text
kata-device-provisioner.katacontainers.io/rtx6000=on
kata-device-provisioner.katacontainers.io/rtx6000-c7aef235-state=on
```

There was no other installation holding the node. The cleanup/reinstall test stopped after uninstall because the hashed state label remained, despite successful removal of the owned boot files. Reinstallation restored those files before further testing.

This is label-bookkeeping behavior, not an SELinux denial: the domain-filtered audit query returned no matches, and the fix changes the label decision without changing permissions.

## Expected behavior

When the last instance releases a node, cleanup should remove its marker and the shared state label. The shared state key itself must not be counted as another instance's ownership marker, even when it falls under `--instance-label-prefix`.

Real markers from other instances must retain their existing semantics: preserve the shared label when another instance is serving, or demote it when only pending instances remain.

## Root cause

In [`shared_label_after`](https://github.com/kata-containers/k8s-job-dispatcher/blob/v0.4.0/src/nodes.rs#L127-L148), the ownership scan excludes the current instance marker and keys outside the configured prefix. It does not exclude `labelling.key`, the shared state key:

```rust
if key == instance.key() || !instance.is_marker(key) {
    continue;
}
```

Consequently, when the shared key falls under that prefix, its own value is interpreted as another installation's state. A non-pending value such as `on` produces `SharedLabel::Keep` even when no other instance exists. A pending value can incorrectly produce `SharedLabel::Demote` rather than removing the last shared label.

The same condition was still present in the [upstream source inspected on 2026-11-21](https://github.com/kata-containers/k8s-job-dispatcher/blob/ee4f42d9eb84119d2d2a112f1e229077e048f17b/src/nodes.rs#L127-L148).

## Minimal reproduction

The decision can be reproduced without a GPU, SELinux, or a cluster:

1. Configure a `NodeLabelling` whose shared key is under its instance-marker prefix.
2. Supply a label map containing only that shared key and the current instance's marker.
3. Call `shared_label_after` and expect `SharedLabel::Remove`.
4. With v0.4.0's condition, the result is `Keep` for a shared value of `on`.

The regression below additionally covers pending values and genuine other-instance markers. The cluster-level reproduction is a successful per-node cleanup dispatched with the flags above, followed by inspection of the remaining node labels.

## Existing reports checked

Checked on **2026-11-21**. Searches of upstream issues and pull requests for cleanup, shared labels, instance markers, and `--remove-node-label` did not identify an open report of this shared-key classification bug.

[PR #26: write more than one label per node](https://github.com/kata-containers/k8s-job-dispatcher/pull/26) is **merged** and explains related extra-label cleanup behavior. This report concerns the primary shared key and its ownership classification; changing extra-label handling alone does not address it. Recheck issue/PR status before filing.

## Proposed fix and validation

Exclude the exact shared key before considering whether a key is another instance marker:

```diff
-        if key == instance.key() || !instance.is_marker(key) {
+        if key == &labelling.key || key == instance.key() || !instance.is_marker(key) {
             continue;
         }
```

The experimental fix was based on v0.4.0, commit `16ff1eae2542c4b0a489fac7e046904daf89d439`. Validation included:

- The new regression failed against the original condition and passed with the fix.
- All **137 unit tests** passed using Rust 1.98.1 on Linux ARM64.
- Formatting and Clippy across all targets with warnings denied passed.
- An amd64 image containing the fix passed the real provisioner cleanup/reinstall test on AlmaLinux 10.3, Kubernetes 1.37.2, and containerd 2.4.2, with SELinux enforcing and an NVIDIA RTX PRO 6000 Blackwell Server Edition.
- The helper verified removal of the owned boot files and both state/ownership labels, preservation of live CC-on/VFIO state after uninstall, and successful reinstallation with restored file labels and baseline contents. The final node was Ready with its state label restored to `on`; no matching provisioner AVCs were reported.

This issue does not require a new SELinux domain or CIL policy. The dispatcher is the API client; the separate provisioner Jobs perform host operations. The relevant change belongs in the dispatcher's shared-label decision logic.

## Regression test

Add this to the existing `src/nodes.rs` test module:

```rust
#[test]
fn the_shared_key_is_not_an_instance_marker_under_the_same_prefix() {
    let labelling = NodeLabelling {
        key: "kata-device-provisioner.katacontainers.io/rtx6000-c7aef235-state".into(),
        pending_value: DEFAULT_PENDING_LABEL_VALUE.into(),
        instance: Some(InstanceMarker::new(
            "kata-device-provisioner.katacontainers.io",
            Some("rtx6000"),
        )),
    };
    for state in ["on", "off", "devtools", DEFAULT_PENDING_LABEL_VALUE] {
        let mut labels = BTreeMap::from([
            (labelling.key.clone(), state.to_string()),
            (
                "kata-device-provisioner.katacontainers.io/rtx6000".into(),
                "on".into(),
            ),
        ]);
        assert_eq!(shared_label_after(&labels, &labelling), SharedLabel::Remove);
        labels.insert(
            "kata-device-provisioner.katacontainers.io/other".into(),
            DEFAULT_PENDING_LABEL_VALUE.into(),
        );
        assert_eq!(shared_label_after(&labels, &labelling), SharedLabel::Demote);
        labels.insert(
            "kata-device-provisioner.katacontainers.io/other".into(),
            "on".into(),
        );
        assert_eq!(shared_label_after(&labels, &labelling), SharedLabel::Keep);
    }
}
```
