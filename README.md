# SPICE & Spectre Syntax Highlighting

Professional syntax highlighting for SPICE circuit simulation netlists in VS Code. Supports **HSPICE**, **Spectre**, **ngspice**, **LTspice**, and **PSpice** dialects with automatic file type detection.

## Features

### Multi-Dialect SPICE Support

- **HSPICE**: `.MEASURE`, `.ALTER`, `.DATA`, `.TEMP`, `.FFT`, `.NET`, parameter expressions (`'...'`), inline comments (`$`)
- **ngspice**: `.CONTROL`/`.ENDC` interactive blocks, control language commands
- **LTspice**: `.STEP`, `.MEAS`, `.BACKANNO`, curly brace expressions (`{...}`)
- **PSpice**: Curly brace expressions, parameter definitions
- **Spectre**: Native syntax with `//` comments, `model`/`subckt`/`ends` keywords, analysis instances, **model and node highlighting**

### Spectre Instance Highlighting

Instance lines are now parsed with full detail:

```spectre
R1 (n1 n2) resistor r=1K
M1 (drain gate source bulk) nmos l=1u w=10u
X1 (in out vdd gnd) opamp gain=100
```

| Element | Example | Highlighting |
|---------|---------|--------------|
| Instance name | `R1`, `M1`, `X1` | Bold pink/blue |
| Node connections | `n1`, `n2`, `drain`, `gate` | Teal/green |
| Master/Model name | `resistor`, `nmos`, `opamp` | Purple |
| Parameters | `r=`, `l=`, `w=` | Cyan |

Subcircuit port names are also highlighted:

```spectre
subckt opamp (in out vdd gnd)
```

### Built-in Color Themes

3 themes specifically tuned for SPICE/Spectre netlists. Switch via `Ctrl+K Ctrl+T` or Command Palette → "Color Theme":

| Theme | Style | Description |
|-------|-------|-------------|
| **SPICE Dark** | Dark | Catppuccin-inspired soft palette |
| **SPICE Ocean** | Dark | GitHub Dark-inspired high contrast |
| **SPICE Light** | Light | GitHub Light-inspired clean look |

> The themes work across all file types, with special attention to SPICE/Spectre token colors.

### Syntax Highlighting Coverage

| Category | Elements |
|----------|----------|
| Comments | `*` full-line, `$` inline (HSPICE), `;` inline (LTspice/ngspice), `//` and `/* */` (Spectre) |
| Directives | Analysis (`.AC`, `.DC`, `.TRAN`, `.OP`, `.NOISE`, ...), output (`.PRINT`, `.PROBE`, ...), structure (`.SUBCKT`, `.MODEL`, `.PARAM`, ...) |
| Devices | Passive/active (`R`, `C`, `L`, `M`, `Q`, `D`, ...), sources (`V`, `I`, `E`, `G`, ...), subcircuit instances (`X`) |
| Numbers | Scale factors (`K`, `MEG`, `M`, `U`, `N`, `P`, `F`, `G`, `T`), scientific notation |
| Expressions | Single-quoted (`'...'`), curly brace (`{...}`), math functions (`sin`, `cos`, `sqrt`, ...) |
| Waveforms | `PULSE`, `SIN`, `EXP`, `PWL`, `SFFM`, `AM` |
| Output | `V()`, `I()`, `VM()`, `VP()`, `VDB()`, `.MEASURE` keywords |

### Editor Features

- **Comment toggling**: `Ctrl+/` to toggle line comments (`*` for SPICE, `//` for Spectre)
- **Code folding**: `.SUBCKT`/`.ENDS`, `.ALTER`/`.ENDALTER`, `.DATA`/`.ENDDATA`, `.CONTROL`/`.ENDC`, `.LIB`/`.ENDL`
- **Bracket matching**: Auto-closing pairs for `()`, `{}`, `[]`
- **Auto-indentation**: Automatic indent/dedent within block directives

## Supported File Extensions

| Extension | Language |
|-----------|----------|
| `.sp` `.spi` `.hsp` `.cir` `.spice` `.spc` `.ckt` `.net` `.inc` `.al` `.cdl` `.mdl` `.sub` | SPICE |
| `.lib` `.mod` | SPICE Library (auto-detected by content) |
| `.scs` `.scsnet` | Spectre |

## Auto-Detection

The extension automatically detects SPICE and Spectre files by:

1. **File extension** (primary)
2. **First line content**: Files starting with `*` (SPICE comment), `.TITLE`, `simulator lang=spice`, or `simulator lang=spectre`
3. **Manual selection**: Always available via the language picker in the status bar

## Scope Reference (for Theme Developers)

| Syntax Element | Scope Name |
|---|---|
| Asterisk comment | `comment.line.asterisk.spice` |
| Dollar comment | `comment.line.dollar.spice` |
| Semicolon comment | `comment.line.semicolon.spice` |
| Block comment | `comment.block.spice` |
| Spectre line comment | `comment.line.double-slash.spectre` |
| Analysis directive | `keyword.control.analysis.spice` |
| Output directive | `keyword.control.output.spice` |
| Structural directive | `keyword.control.structure.spice` |
| HSPICE directive | `keyword.control.hspice.spice` |
| LTspice directive | `keyword.control.ltspice.spice` |
| ngspice directive | `keyword.control.ngspice.spice` |
| .END directive | `keyword.control.end.spice` |
| Device instance | `entity.name.function.device.spice` |
| Source instance | `entity.name.function.source.spice` |
| Subcircuit instance | `entity.name.function.subckt-instance.spice` |
| Spectre instance name | `entity.name.function.instance.spectre` |
| Spectre master/model | `support.class.master.spectre` |
| Spectre node name | `variable.other.node.spectre` (supports bus: `data<0>`, `A[7:0]`) |
| Spectre port name | `variable.other.port.spectre` (supports bus: `data<0>`, `A[7:0]`) |
| Subcircuit name | `entity.name.type.subckt.spice` / `.spectre` |
| Model name | `entity.name.type.model.spice` / `.spectre` |
| Model type | `storage.type.model.spice` / `.spectre` |
| Waveform function | `support.function.waveform.spice` |
| Math function | `support.function.math.spice` / `.spectre` |
| Output variable | `support.function.output-variable.spice` |
| Numeric with scale | `constant.numeric.spice` / `.spectre` |
| Scale factor | `constant.numeric.scale-factor.spice` / `.spectre` |
| Operator | `keyword.operator.spice` / `.spectre` |
| Parameter name | `variable.parameter.spice` / `.spectre` |
| Global node | `variable.language.global-node.spice` |
| Continuation | `punctuation.separator.continuation.spice` |
| Measure keyword | `keyword.control.measure.spice` |

## License

MIT
