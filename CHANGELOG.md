# Change Log

## 1.2.0

Fixes and improvements:

- **Fixed subckt highlighting**: `subckt` keyword, cellname, and port names now correctly highlighted with begin/end + fallback match pattern
- **Fixed instance highlighting**: Instance name, nodes, and master name now correctly highlighted with begin/end + fallback match pattern
- **Bus signal name support**: Node and port names with bus notation like `data<0>`, `A<3:0>`, `bus[7:0]` are now highlighted
- **Master name capture fix**: End pattern uses negative lookahead `(?!=)` to avoid capturing parameter names as master names
- Updated CHANGELOG and README for v1.1.0

## 1.1.0

Enhanced Spectre highlighting and color themes:

- **Spectre instance model/node highlighting**: Instance lines like `R1 (n1 n2) resistor r=1K` now separately highlight the instance name, node connections, and master/model name
- **Spectre subckt port highlighting**: Port names in `subckt` definitions are now distinctly highlighted
- **3 built-in color themes**: SPICE Dark, SPICE Ocean, SPICE Light — switch via `Ctrl+K Ctrl+T`
- New Spectre scopes: `variable.other.node.spectre`, `variable.other.port.spectre`, `support.class.master.spectre`
- Added Spectre control keywords: `bind`, `creatend`

## 1.0.0

Initial release:

- SPICE syntax highlighting for HSPICE, ngspice, LTspice, PSpice
- Spectre native syntax highlighting
- Multi-dialect dot-statement support (analysis, output, structure, HSPICE-specific, LTspice-specific, ngspice `.CONTROL` blocks)
- Device instance name highlighting (passive/active, sources, subcircuit instances)
- Numeric literals with SPICE scale factors (T, G, MEG, K, M, U, N, P, F)
- Expression highlighting (single-quoted and curly brace)
- Source waveform functions (PULSE, SIN, EXP, PWL, SFFM, AM)
- Output variable functions (V, I, VM, VP, VDB, VR, VI, etc.)
- `.MEASURE` keyword highlighting
- Comment toggling, code folding, bracket matching, auto-indentation
- Automatic file type detection by extension and first-line content
