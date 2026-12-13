# libvirt-group

The `libvirt` group, present before a libvirt package is configured.

The `libvirt-group` candy creates the group when it is missing. On Ubuntu 26.04 the libvirt
package's maintainer script uses the group before creating it and logs a `fatal:` line, which
charly's deploy log gate rejects.

## How to use it

A candy that installs libvirt composes it with `require:`, which orders it ahead of that candy's
packages:

```yaml
virtualization:
  candy:
    require:
        - '@github.com/opencharly/layer-libvirt-group:<tag>'
```

`opencharly/pod-virtualization` composes it this way.
