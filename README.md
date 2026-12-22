# rattle-ebpf

RFC 9669 Linux eBPF 64-bit ISA assembler/disassembler, static DAG/bounds/init verifier & deterministic VM — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_ebpf`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_ebpf_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
