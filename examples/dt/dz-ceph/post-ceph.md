# Complete the deployment after Ceph

Run these commands from the root of the `architecture` repository:

```shell
oc project openstack
```

## Review the generated Ceph values

Ensure that `examples/dt/dz-ceph/control-plane/ceph-conf-files.yaml`
contains Ceph client configuration for `az0`, `az1`, and `az2`, and
that no `CHANGE_TO_CEPH_FSID_*` placeholder remains in
`examples/dt/dz-ceph/control-plane/ceph-storage.yaml`.

There are no Nova Ceph values to review: Nova is intentionally not
configured to use Ceph (see
[Nova is intentionally not configured with Ceph](#nova-is-intentionally-not-configured-with-ceph)).

The post-Ceph deployment values select the NodeSet and service list for each
rack:

- `examples/dt/dz-ceph/edpm-post-ceph/deployment/r0/values.yaml`
- `examples/dt/dz-ceph/edpm-post-ceph/deployment/r1/values.yaml`
- `examples/dt/dz-ceph/edpm-post-ceph/deployment/r2/values.yaml`

The defaults deploy Nova on both the `compute-0` and `compute-1` hosts in each
rack. The `compute-1` nodes receive Nova after their Ceph configuration is
available. Adjust these files only if the NodeSet names or service lists have
been customized.

## Update the control plane to use Ceph

Build and apply the post-Ceph control-plane overlay. It enables the Ceph-backed
Cinder and Glance services and mounts the generated client configuration.

### Enable Cells per Zone (Optional)

The [post ceph control plane kustomization](control-plane/kustomization.yaml) includes
the [nova-single-cell.yaml](control-plane/pre-ceph/nova-single-cell.yaml) patch file in
the patches list. This results in all compute nodes being deployed in a single cell.
To deploy a separate Compute cell per availability zone, update the kustomization to
remove the nova-single-cell patch.

```shell
kustomize build examples/dt/dz-ceph/control-plane > control-plane-post-ceph.yaml
oc apply -f control-plane-post-ceph.yaml
oc -n openstack wait openstackcontrolplane controlplane \
  --for condition=Ready \
  --timeout=180m
```

## Nova is intentionally not configured with Ceph

Cinder (the `volumes` pool) and Glance (the `images` pool) use the Ceph
cluster of their availability zone. Nova does not use the `vms` pool for
ephemeral storage. The post-Ceph deployment runs the same `nova-custom-azN`
service that the [compute NodeSets](data-plane.md) define, so no
`03-ceph-nova.conf` with `[libvirt] images_type=rbd` is rendered on the
compute nodes. Nova keeps its default `images_type=qcow2` and stores the
root, ephemeral disks, swap and config-drive disks of each instance under
`/var/lib/nova/instances` on the compute node that runs it.

This is deliberate. Nova assumes that every compute node with
`images_type=rbd` shares one Ceph cluster. Each availability zone in this
topology has its own Ceph cluster, so that assumption does not hold:

- With `images_type=rbd`, Nova treats the storage as shared and a live
  migration copies no disks. Every per-instance image
  (`vms/<uuid>_disk`, `_disk.eph<i>`, `_disk.swap` and `_disk.config`)
  stays in the `vms` pool of the zone that spawned the instance.
- When Nova migrates such an instance it rewrites the monitors of these
  disks to the source host's Ceph cluster. A migration away from the
  spawn zone and back again fails because the destination looks for the
  image in a cluster that does not have it, and the instance goes to
  `ERROR`.
- Deleting an instance while it is in another zone leaves its images in
  the spawn zone's `vms` pool.

With local ephemeral storage a live migration between zones becomes a
block migration which copies the local disks to the destination. The
`config_drive_format = vfat` setting in `nova-extra-config-azN` makes
the config drive a writable disk so that it is copied too (see
[data-plane.md](data-plane.md#nova-ephemeral-storage-is-not-on-ceph)).
Volume-backed instances keep their root disk in Ceph and only copy the
config drive. Image-backed instances need enough space in
`/var/lib/nova` on each compute node.

The `ceph-client` and `libvirt` services are still required: they
install `/etc/ceph/azN.conf` and the CephX keyrings, and create the libvirt
secrets that the compute nodes use to attach Cinder RBD volumes.

See https://redhat.atlassian.net/browse/OSPRH-41009 for more information.

## Complete the Nova deployment in each rack

Each deployment targets the rack's compute NodeSet, which contains both
compute VMs, and runs the rack's `nova-custom-azN` data-plane service.
Build and apply the three deployments separately so that each rack is
configured with the Ceph client configuration and Glance endpoint of its
own availability zone.

```shell
kustomize build examples/dt/dz-ceph/edpm-post-ceph/deployment/r0 > edpm-post-ceph-r0.yaml
kustomize build examples/dt/dz-ceph/edpm-post-ceph/deployment/r1 > edpm-post-ceph-r1.yaml
kustomize build examples/dt/dz-ceph/edpm-post-ceph/deployment/r2 > edpm-post-ceph-r2.yaml

oc apply -f edpm-post-ceph-r0.yaml
oc apply -f edpm-post-ceph-r1.yaml
oc apply -f edpm-post-ceph-r2.yaml

oc -n openstack wait openstackdataplanedeployment edpm-post-ceph-r0 \
  --for condition=Ready --timeout=180m
oc -n openstack wait openstackdataplanedeployment edpm-post-ceph-r1 \
  --for condition=Ready --timeout=180m
oc -n openstack wait openstackdataplanedeployment edpm-post-ceph-r2 \
  --for condition=Ready --timeout=180m
```
