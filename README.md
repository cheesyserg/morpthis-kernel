# morpthis-kernel

The kernel side of Morpthis on the **TempoTec Variations V1** (Ingenic X1600):
the V1 kernel the firmware ships, the kit and configuration it is built from,
and the Morpthis kernel modules.

| Path | What it is |
| --- | --- |
| `v1/kernel.json` | the pin of the shipped kernel: Linux 4.4.94+, zram (LZ4, 24 MiB), its SHA-256, size, device tree hash, source commit, configuration hash |
| `v1/v1-kernel.sha256` | the same hash, in `sha256sum` form |
| `v1/configs/` | the V1 configuration: the fragments (`required`, `parity`, `stock-compat`, `zram`) and `tempotec_v1-final.config`, the full configuration of the shipped kernel (its hash is `config_sha256` in the pin) |
| `v1/board/` | the symbols the V1's vendor modules import (`modules-need.txt`) and export (`hiby-exports.txt`) |
| `v1/kit-patches.sha256`, `v1/kit-kernel-only.patch` | the hashes of the 18 kernel patches the V1 kernel was built with, and the kit change that builds the xImage alone |
| `kit/` | [hiby-custom-kernel](https://github.com/Jepl4r/hiby-custom-kernel) at `4c7d47e`, unchanged (GPL-2.0, see `kit/LICENSE` and `kit/README.md`) |
| `modules/morpthis_led/` | `morpthis_led.ko`, the status light's engine |
| `scripts/build_modules.sh` | builds the modules |
| `scripts/build_kernel.sh` | rebuilds the kernel from source, and the modules against that tree |

## The kernel

The firmware uses the prebuilt `v1-zram-xImage` from the `build-inputs`
release of [Starnished66/compas-firmware](https://github.com/Starnished66/compas-firmware),
pinned by `v1/kernel.json`. It is the stock V1 kernel's version (`4.4.94+`,
so every vendor module loads unchanged) rebuilt from Ingenic's SDK with the
kit's patches and compas-kernel's USB DAC feedback patch, with compressed RAM
swap added and the stock device tree kept byte for byte. The packer in
`morpthis-player` (`morpthis-packer/`) checks the hash, the size bound, the
uImage CRCs and the device tree against the stock kernel of the image it
repacks before it replaces anything, and installs the zram hook
(`S31morpthis_zram`) with it.

As its pin says, the kernel was statically checked rather than validated on
hardware before it was published; Morpthis ships it on that basis.

### Rebuilding it

Ingenic's SDK is not redistributable, so it is not here. With it:

```sh
scripts/build_kernel.sh --sdk ingenic-linux-kernel4.4.94-x1600-v6.0-20240606.tar.bz2 --stock v1.upt
```

This runs the kit's own Docker build for a `tempotec_v1` board (device tree
taken from your stock firmware and checked against the pin), builds the
modules against the same tree, and compares the resulting configuration with
`v1/configs/tempotec_v1-final.config`. The xImage is not byte-identical to the
pinned one (the build stamps a host and a date, and the published image was
recompressed with zopfli), so the firmware keeps shipping the pinned image.

## morpthis_led.ko

The V1's status light is an SGM31324 RGB controller on I2C bus 0 at `0x30`.
The player used to drive it from userspace over `/dev/i2c-0`; this module is
that engine in the kernel. Same registers, same level ladder, same effects
(cross-fade, quadratic fade-out, blink, hardware breathing), and on top of it:

- fades are kernel work on a 10 ms step, unaffected by the interface thread;
- a register shadow, so a step that does not change a register does not send it;
- the blink wakes no process;
- the light goes out at any reboot or power-off, and the shadow is dropped
  across a suspend.

Interface, under `/sys/devices/platform/morpthis-led/`:

| Node | |
| --- | --- |
| `render` (w) | `MODE R G B PERIOD DUTY FADE TRANSITION_MS STEP_MS` -- MODE 0 steady, 1 breathing, 2 blink, 3 off; levels 0-79 |
| `busy` (r) | 1 while a fade runs |
| `wait` (r) | waits up to 50 ms for the fade to end, then reads as `busy` |
| `regs` (r) | the register shadow |
| `resync` (w) | forget the shadow |

```sh
echo "0 0 79 40 0 0 0 500 10" > /sys/devices/platform/morpthis-led/render   # fade to teal
echo "3 0 0 0 0 0 0 500 10"   > /sys/devices/platform/morpthis-led/render   # fade out
```

The player loads it itself (`/module_driver/morpthis_led.ko`), after unloading
the vendor's `leds_sgm31324_add`, and falls back to its own I2C path when the
module is missing, refuses to load, or a previous boot never finished loading
it (`/usr/data/.morpthis_led_loading`). `[led] kernel_driver = 0` in
`device_config.ini` keeps it on the I2C path.

### Building it

```sh
scripts/build_modules.sh out/
```

Needs a MIPS cross compiler (`mipsel-linux-gnu-gcc`, e.g. Ubuntu's
`gcc-10-mipsel-linux-gnu`; `CROSS_COMPILE` overrides). Without `KDIR` it builds
against mainline linux-4.4.94 configured with the V1's own configuration --
the machine is the one thing mainline lacks, and every option a module's ABI
depends on is checked after configuring. The result must carry the V1
kernel's vermagic, `4.4.94+ preempt mod_unload MIPS32_R2 32BIT`, or the
script fails. Every symbol the module imports is a core kernel export present
in the shipped image. With `KDIR` pointing at the real tree (what
`build_kernel.sh` leaves behind) it builds against that instead.

## Licence

GPL-3.0 for this repository (`LICENSE`); `kit/` is GPL-2.0 (`kit/LICENSE`),
and `morpthis_led.c` is GPL-2.0, as kernel code. The V1 configuration, the
symbol lists, the kit patch and the pin come from
[Compás firmware](https://github.com/Starnished66/compas-firmware)
(`firmware/kernel/`, GPL-3.0).
