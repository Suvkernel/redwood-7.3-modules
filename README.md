# redwood 7.3 modules

The vendor and out-of-tree kernel modules for the Redmi Note 12 Pro 5G /
POCO X5 Pro 5G (`redwood`, SM7325) on Linux 7.3. It covers the Qualcomm
techpack drivers (display, GPU, audio, camera, Wi-Fi, mobile data,
TrustZone) and redwood's board drivers, built against
[redwood-7.3-kernel](https://github.com/xiaomi-sm7325-devs/redwood-7.3-kernel).

Together with the in-tree modules, this makes up the 282 modules the
flashable zip ships: 207 in-tree and 75 from here. The HyperOS-only modules
are built here as well and shipped separately.

The trees come from
[redwood-6.18-modules](https://github.com/xiaomi-sm7325-devs/redwood-6.18-modules)
and are changed only where 7.3 requires it. Each commit states what changed
and why.

## Layout

| Directory | Modules | What it is |
|---|---|---|
| `display-drivers` | `msm_drm` | Snapdragon display (SDE/DSI), M20 panel |
| `graphics-kernel` | `msm_kgsl` | Adreno 642L GPU (KGSL) |
| `mm-drivers` | `msm_ext_display` | External display glue for display and audio |
| `audio-kernel` | `machine_dlkm`, `q6_dlkm`, `bolero_cdc_dlkm`, `wcd938x_dlkm`, `wsa883x_dlkm`, … | lahaina/yupik audio: ADSP (Q6/APR), Bolero macros, WCD codecs, SoundWire |
| `camera-kernel` | `camera` | Spectra (Titan 570) camera |
| `securemsm-kernel` | `qseecom_dlkm`, `smcinvoke_dlkm`, `qce50_dlkm`, `qcedev-mod_dlkm`, `qcrypto-msm_dlkm`, `qrng_dlkm`, `hdcp_qseecom_dlkm`, `smmu_proxy_dlkm` | TrustZone clients and crypto engine |
| `wlan` | `wlan` (qcacld-3.0), `icnss2`, `cnss_*`, `wlan_firmware_service` | WCN6750 Wi-Fi |
| `dataipa` | `ipam`, `ipanetm`, `gsim` | IPA hardware offload |
| `datarmnet`, `datarmnet-ext` | `rmnet_core`, `rmnet_ctl`, `rmnet_mem` | rmnet mobile data |
| `nfc-driver` | `nxp-nci` | NXP NFC |
| `redwood` | see below | redwood's board drivers |
| `bringup` | | Build scripts and source converters |

### redwood drivers

| Module | Hardware |
|---|---|
| `goodix_berlin_core`, `goodix_berlin_spi` | Goodix Berlin-D touch (mainline driver) with double tap to wake |
| `focaltech_touch`, `xiaomi_touch` | Focaltech touch and Xiaomi's touch feature interface |
| `snd-soc-aw88261`, `snd-soc-aw88395-lib` | AW88261 smart speaker amplifiers (mainline driver) |
| `aw8697-haptic` | AW8697 haptics |
| `goodix_fp`, `xiaomi_fp` | Fingerprint |
| `msm-vidc` | Video codecs (lahaina msm_vidc) |
| `frpc-adsprpc` | Legacy FastRPC (`/dev/adsprpc-smd`) |
| `btpower`, `bt_fm_slim` | WCN6750 Bluetooth power and the FM/BT SLIMbus link |
| `ir-spi` | IR blaster |
| `mi_thermal` | Xiaomi thermal interface |
| `sched-cass`, `sched-wlt` | CASS task placement and its load tracking, used instead of WALT |
| `subsys_compat`, `ioncompat` | Shims for interfaces the vendor userspace still uses |
| `usbrole` | Keeps the USB controller role while UCSI on the ADSP reports nothing |
| `mi_disp`, `millet`, `metis`, `migt`, `low_lat_mem` | HyperOS only |
| `bootlog`, `logcap`, `testguard` | Bring-up only, not shipped |

## 7.3 changes

The main changes against the 6.18 trees:
- `msm_drm`: atomic state for the bridges, and DPMS change detection reads the old CRTC state, so the touch driver gets the blank event
- `msm_kgsl`: wait-any timeline waits use `dma_fence_wait_any_timeout()`, since 7.3 dropped `signal_on_any`
- `camera`: IOVA allocation fixed for the 7.x `bitmap_find_next_zero_area()`
- `sched-cass`: handles the missing `exec_ctx` that 7.3 proxy execution passes to `find_lowest_rq`
- `smcinvoke`, workqueues and other drivers adjusted for 7.3 API and trace checks

## Building

The kernel's `build.sh modules` step builds everything. To run the scripts
in `bringup/` directly, they expect this layout under `R` (`~/r73`):

```
$R/redwood-7.3-kernel   kernel source
$R/out                  kernel build (O=), after "Image modules"
$R/redwood-7.3-modules  this repository
$R/vb                   work directory for the module builds
```

Set `R` for another location, and `CLANG` for the Clang `bin` directory
(default `~/tc/clang-r596125/bin`):

```sh
export R=~/r73 PAHOLE=<pahole>
B=$R/redwood-7.3-modules/bringup
bash $B/build-vendor73.sh    # mm-drivers, display, GPU, securemsm, audio
bash $B/build-data73.sh      # rmnet_mem, IPA, rmnet
bash $B/build-wlan73.sh      # WCN6750 platform drivers, qcacld-3.0
bash $B/build-misc73.sh      # NFC, camera
bash $B/build-redwood73.sh   # redwood drivers
```

Each tree builds in its own copy under `$R/vb`, with its log beside it.
The `.ko` files end up in `$R/vb/<tree>`. Strip them with
`llvm-strip --strip-debug` before they go into a ramdisk.

Notes:
- Rebuild every module whenever the kernel version changes. The vermagic is strict.
- `sync_fence` and `hw_fence` are expected to fail. yupik doesn't use them.
- datarmnet needs `CONFIG_IPA3`, which the script sets. Without it, every `rmnet_data` link fails with -ENOMEM.
- Out-of-tree trees don't pass `out/Module.symvers` in `KBUILD_EXTRA_SYMBOLS`. modpost already reads it through `O=`.

## License

GPL-2.0, like the drivers themselves. Each tree keeps its own license
headers.

Ported and maintained by Suvojeet Sengupta.
