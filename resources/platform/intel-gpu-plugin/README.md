# Intel GPU device plugin

[daemonset.yaml](daemonset.yaml) runs the [Intel GPU device plugin](https://github.com/intel/intel-device-plugins-for-kubernetes) on `hades-02` (`kube-system`). It advertises the node's integrated GPU (HD Graphics 520) as `gpu.intel.com/i915`; [Jellyfin](../../media/jellyfin/README.md) requests one for VA-API transcoding.

The device is not shared: one pod holds it at a time (`-shared-dev-num` defaults to 1).
