# Changelog

## 0.2.0 — 2026-12-02

The register reads and writes are devices-nv's `RegPort`, and `PcaLink` is smaller by the two methods that carried them.  The release depends on devices-nv 0.4.1, as 0.1.3 does.

### Breaking

- **`PcaLink` has the supertrait `RegPort` and no longer declares `link_read` and `link_write`.**  A type that implements `PcaLink` for a bus of its own moves them into an `impl RegPort`: `link_read` is `read_regs`, `link_write` is `write_regs`, and `write_reg`, which writes one register, is new.  *Migration:* with `use dev_bus.{ RegPort }`,

  ```novo
  impl RegPort for MyLink
      fn read_regs(self, reg: Int, n: Int, var dst: DevBytes) -> Bool [hw]
          ...
      fn write_reg(self, reg: Int, v: Int) -> Bool [hw]
          ...
      fn write_regs(self, reg: Int, src: DevBytes) -> Bool [hw]
          ...

  impl PcaLink for MyLink
      ...                      // link_call, link_wait, link_output and link_setup stay where they are
  ```

  The package's own `Pca9685Link` is migrated.  A caller that holds one is unaffected.

### Deprecated

- `reg_read` and `reg_write` are one-line functions over `RegPort.read_reg` and `RegPort.write_reg`.  Each warns W1001 at a call with the replacement named, and is removed in the next release.  `PcaLink` itself is the driver's trait and stays.

### Changed

- The driver reads and writes registers with `RegPort`'s `read_reg` and `write_reg`, and the channel registers with `read_regs` and `write_regs`.  The package keeps `link_ready`, which drives the OE pin high before it makes it an output, which `wiring_i2c_setup` does not.
- Image size of `examples/servo_sweep.nv`, flash total, before and after: 15,184 and 15,120 bytes on nrf52840-dk, 16,180 and 16,116 on nrf54lm20-dk, 16,788 and 16,724 on frdm-mcxn947, and 7,460 on nrf52-qemu before and after.
- The suite gains a test of the two deprecated functions and the link double implements `RegPort`.

## 0.1.3 — 2026-11-29

The package asks for devices-nv ^0.4.1, the release the migrated drivers ask for, and for novo 0.26.3 or later, for the clamp that the standard library holds.

### Changed

- `servo_us_of` holds the angle to 0 to `range_deg` with `int.clamp`.  No signature and no answer changed.
- The package keeps `PcaLink` and its own `reg_read` and `reg_write`: the link writes a run of bytes from a register, where devices-nv's `RegPort.write_reg` writes one value, so `RegPort` does not apply.  `link_ready` keeps its body because it drives the OE pin high before it makes it an output, which `wiring_i2c_setup` does not.
- Image size of `examples/servo_sweep.nv`, flash total, before and after: 15,504 bytes on nrf52840-dk, 16,564 on nrf54lm20-dk, 17,228 on frdm-mcxn947 and 7,780 on nrf52-qemu, equal in each.

## 0.1.2 — 2026-11-27

The README example and `examples/servo_sweep.nv` call `pwm.servo_pulse_us` and `pwm.led_duty` without a binding.  No signature of the package changed.

## 0.1.1 — 2026-11-23

The package asks for embedded-hal-nv ^0.4.0 (was ^0.3.2) and devices-nv ^0.4.0 (was ^0.3.2), the minor of both trait packages that the other drivers and the board packages ask for, so one version of each serves a program that takes this package beside any of them.  Under the older ranges, a program that named this package and a driver on 0.4 stopped with "no version of 'embedded-hal-nv' satisfies every requirement".

No signature of the package changed; the suite passes without an edit.

The device program builds for the boards its README names, flash nrf52840-dk 15,992 B before and 15,936 B after; nrf54lm20-dk 17,072 B before and 17,012 B after; frdm-mcxn947 17,712 B before and 17,676 B after; nrf52-qemu 7,988 B before and 7,996 B after.

## 0.1.0

The first release: a driver for NXP's PCA9685 sixteen-channel, 12-bit PWM
controller on an I2C bus.

- `Pca9685`, the type a board's device table builds, implementing
  embedded-hal-nv's `Pwm` per channel, with its own methods for the
  frequency, an LED's duty, a servo's pulse in microseconds, a pulse with a
  phase, sleep and wake, and the OE pin.
- The prescale from the oscillator and the wanted frequency by the data
  sheet's formula, rounded to the nearest and held to 3 to 255, for the
  internal 25 MHz oscillator and for an external clock up to 50 MHz, and
  the frequency and the period a prescale gives.
- The per-channel ON and OFF counts with the full-on and full-off bits, the
  wrap of the OFF count past the end of the period, and the ALL_LED
  registers for all sixteen channels at once.
- The start sequence: auto-increment on, the external clock switched in
  while asleep, MODE2 (output driver, invert, change on acknowledge,
  OUTNE), the prescale checked by a read, every output off, the 500
  microsecond oscillator wait, and the OE pin driven low last.
- The sleep and restart sequences, with RESTART masked out of every write
  of MODE1 that is not a restart.
- The all-call address and the three sub-addresses as configuration, and
  the software reset.
- The suite runs over a double of the part and covers every line of
  `src/`.
- The device program `examples/servo_sweep.nv`, a servo and an LED on a
  breakout. Built for the nRF52840-DK it is 20,096 B of flash, for the
  nRF54LM20-DK 21,072 B and for the FRDM-MCXN947 22,280 B; before the Nordic
  buses landed, with the register paths left out, the two DK images were
  12,680 B and 13,524 B.

### Known

- Hardware verification: NOT VERIFIED. No board carries a PCA9685.
- The device program builds for the nRF52840 DK and the nRF54LM20 DK, which
  drive I2C with TWIM0 and TWIM22, so their images carry the register paths.
  A reply from the part over either bus is NOT VERIFIED.
- The `Pwm` trait of embedded-hal-nv 0.3.2 has no place for what the part
  does beyond a duty: its methods answer nothing, so a refusal is not seen
  through the trait; `init` takes a frequency for one channel where the
  part has one for all sixteen; and the duty is in parts per thousand where
  the part counts 4096. The module's functions answer `Bool` and counts.
- Not implemented: `Identifiable`, because the part has no identification
  register; the test mode register; a bus clock above 400 kHz.
