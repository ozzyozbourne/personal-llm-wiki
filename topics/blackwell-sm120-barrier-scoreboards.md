# Blackwell SM120 barrier scoreboards

This community reverse-engineered SASS reference describes how Blackwell SM120 tracks instruction dependencies. In the standard scheduling layout, a write barrier tracks when a destination becomes available, a read barrier tracks outstanding use of source operands, and a wait mask selects the scoreboard entries that must clear before issue. Control-word interpretation can vary by instruction class.

- [Barrier scoreboard system](https://kacper-daftcode.github.io/blackwell-isa/SM120_ISA_REFERENCE.html#barrier-scoreboard-system)
- [ISA database](https://github.com/kacper-daftcode/blackwell-isa)
- [Related GPU programming exercises](trentorch-modules.md)
