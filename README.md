# z80-cadence

The cadence every Z80 machine shares: two CPU half-cycles per machine
T-state, with the interrupt pins fed before each. It is a small driver trait
for machines, not a chip, packaged as a Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-z80-cadence`](https://github.com/emu198x/z80-cadence/tree/main/crates/emu198x-z80-cadence) | [crates.io](https://crates.io/crates/emu198x-z80-cadence) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. Thirteen Z80 machines across eleven families use
it, from the CPC to the Tatung Einstein.

## What it models

The crate has one trait, `Z80Machine`. `Z80::tick` advances one half-cycle,
so a machine T-state is two ticks, with the interrupt pins fed before each so
the CPU samples `/INT` at the instruction boundary inside its own tick and
not half a T-state stale.

A machine that owns an `emu198x-zilog-z80` implements the hooks in the order
its hardware runs them, and gets `advance_tstates`, `advance_halfcycles` and
`tick_one_halfcycle` in return. Per T-state the order is:

1. `before_tstate`, once, at the first CPU edge.
2. At each of the two CPU edges: `feed_interrupt_pins`, then
   `tick_cpu_and_bus` if `cpu_clock_active`, then `tick_chips_halfcycle`.
3. `tick_chips`, once, after the second edge.

The master half-cycle counter runs at `cpu_divisor` ticks per T-state. The
default divisor of 2 makes every master tick a CPU edge; a machine with a
faster master crystal raises it. When the CPU clock is gated, the pins are
still fed, because the Z80 latches them on its own schedule.

The crate owns no frame loop and schedules no chips. How a frame is paced,
and how other chips are clocked, stays with the machine. It depends on
nothing, not even the CPU crate.

This is not silicon, so there are no chip revisions to cover.

## Using it

```rust
use emu198x_z80_cadence::Z80Machine;

struct Machine {
    hc: u64,
    cpu_ticks: u64,
}

impl Z80Machine for Machine {
    fn hc(&self) -> u64 {
        self.hc
    }
    fn hc_mut(&mut self) -> &mut u64 {
        &mut self.hc
    }
    fn feed_interrupt_pins(&mut self) {}
    fn tick_cpu_and_bus(&mut self) {
        self.cpu_ticks += 1;
    }
}

let mut machine = Machine { hc: 0, cpu_ticks: 0 };
machine.advance_tstates(100);
assert_eq!(machine.cpu_ticks, 200); // two CPU half-cycles per T-state
```

The [API documentation](https://docs.rs/emu198x-z80-cadence) is on docs.rs.

## How it is checked

The crate has unit tests in its source and no test directory. They record the
order of hook calls from a stub machine. They check the crate against its own
stated order and name no hardware source or reference emulator.

| Area | Checked against |
|---|---|
| One T-state is two CPU edges with pins fed before each | The hook order documented on the trait; no outside source named |
| `advance_tstates` applies the factor of two | The same |
| A faster master clock keeps the CPU edges at phase 0 and half | The same |
| A gated CPU still has its pins fed | The same |
| Half-cycle steps compose into whole T-states; a divisor below 2 panics | The same |

No test here drives a real Z80, or compares a machine built on this crate with
a recording from real hardware.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Az80-cadence),
where this crate's issues carry the `chip:z80-cadence` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this crate.

## Uncertainties

Nothing is recorded as uncertain.

## Not modelled

- **Chip scheduling.** Machines schedule their chips three different ways: a
  3:2 dot accumulator, an exact-Hz accumulator and a divide-by-2 phase
  toggle. Each keeps its own inside the hooks, so none of that is here.
- **Frame pacing.** A fixed T-state budget, a VDP raster wrap or an NMI
  display is the machine's business, so the crate has no frame loop.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which crate is at fault before filing.

The most useful reports name the machine, include the program or timing
sequence, and say what real hardware does and how you know: a manual page, a
recording, or a measurement.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/z80-cadence/blob/main/crates/emu198x-z80-cadence/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
