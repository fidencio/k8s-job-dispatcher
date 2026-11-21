# Shared-state label cleanup regression

Base: upstream v0.4.0, commit 16ff1ea. Unpublished experiment.

The provisioner uses a shared state key and an instance marker under the same
label prefix. shared_label_after incorrectly counted the shared key itself as
another installation, retaining the state label after successful uninstall.
Exclude the exact shared key before considering other instance markers.

The regression covers on/off/devtools/pending values, removal when no other
instance exists, demotion for another pending instance, and preservation for
another serving instance. The fix changes no hardware or SELinux permissions.

Validation: the new regression fails against the original condition and passes
with the fix. All 137 unit tests, cargo fmt --check, and Clippy across all
targets with warnings denied passed using Rust 1.98.1 on Linux ARM64.
The subsequent target amd64 build and cluster cleanup/reinstall test passed:
the helper verified removal of the owned files and both ownership/state
labels, live CC-on/VFIO preservation, restored boot-file contexts and baseline
contents after reinstall, and no matching provisioner AVCs. The final node
was Ready with its hashed state label restored to on.

Build on the amd64 lab node:

```bash
sudo podman build --build-arg BUILDPLATFORM=linux/amd64 \
  --build-arg TARGETARCH=amd64 \
  -t localhost/k8s-job-dispatcher:label-cleanup-test .
sudo podman save --format oci-archive \
  -o /var/tmp/k8s-job-dispatcher-label-cleanup.tar \
  localhost/k8s-job-dispatcher:label-cleanup-test
sudo /usr/local/bin/ctr -n k8s.io images import \
  /var/tmp/k8s-job-dispatcher-label-cleanup.tar
```

The provisioner's test-values.yaml must select this dispatcher image and the
previously imported confined-test-sysfs hardware payload. Upgrade the installed
release with those values before testing uninstall: Helm executes the cleanup
hook stored in that release. Then run the cleanup/reinstall helper. Do not
reboot while the boot configuration is temporarily absent.
