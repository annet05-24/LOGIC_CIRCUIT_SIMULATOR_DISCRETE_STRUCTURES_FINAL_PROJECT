# Logic Circuit Simulator

CS 221: Discrete Structures and Theory, Ashesi University.

A Python program that turns a propositional logic expression into a digital logic
circuit. Type an expression, see the circuit built from **AND, OR and NOT** gates,
switch the inputs on and off, and watch the signals travel through the wires.

```
(A AND B) OR NOT C  -->  parse and simplify  -->  build gates and wires  -->  draw and simulate
```

## Features

- Parses an expression into an abstract syntax tree (AST)
- Reports clear error messages for invalid input
- Simplifies the expression using Boolean algebra laws
- Rewrites implication and biconditional into AND, OR and NOT
- Generates the complete truth table
- Draws the circuit with an automatic layout and separate wire tracks
- Lets you toggle inputs: green wires carry 1, grey wires carry 0
- Highlights the matching truth table row and checks it against the circuit output
- Symbol buttons with a "smart mode" that greys out symbols that cannot come next

## Getting started

You need **Python 3.9 or later** with Tkinter. Nothing else has to be installed.
On Linux you may need `sudo apt install python3-tk`.

```bash
git clone https://github.com/annet05-24/LOGIC_CIRCUIT_SIMULATOR_DISCRETE_STRUCTURES_FINAL_PROJECT.git
cd LOGIC_CIRCUIT_SIMULATOR_DISCRETE_STRUCTURES_FINAL_PROJECT
python main.py
```

Type an expression, press **Enter** or click **Build circuit**, then tick the input
boxes to change their values.

## Writing expressions

Variables are single uppercase letters, `A` to `Z`. Brackets `( )` group parts of
an expression.

| Operator | Ways to type it | Binds |
|---|---|---|
| Not | `NOT`  `~`  `!`  `¬` | tightest |
| And | `AND`  `&`  `&&`  `∧` | |
| Or | `OR`  `\|`  `\|\|`  `∨` | |
| Implies | `IMPLIES`  `->`  `=>`  `→` | |
| Biconditional | `IFF`  `<->`  `<=>`  `↔` | loosest |

Examples:

```
(A AND B) OR NOT C
A -> B
A <-> B
(A OR B) AND (NOT A OR C)
```

The circuit is built from the **simplified** expression, so it can be smaller than
what you typed. For example, `A OR (A AND B)` becomes just `A`. Expressions that are
always true or always false, such as `A OR NOT A`, are still drawn with gates.

## Running the tests

```bash
python -m unittest discover -s tests -v
```

There are 43 tests covering parsing, the circuit and its layout, smart mode, and
integration tests that compare the circuit output with the truth table.

## How it works

| Part | Files | Owner |
|---|---|---|
| Parsing and logic engine | `logic_engine.py`, `logic_sim/parsing/` | Mercy Buyanzi |
| Circuit generation, layout and simulation | `logic_sim/circuit/` | Marinus Yao Norvor |
| User interface | `logic_sim/ui/` | Annet Nassuuna |

The interface reaches the other two parts only through `logic_sim/backend.py`.

## Project structure

```
.
├── main.py              # starts the app
├── logic_engine.py      # tokenizer, parser and simplification rules
├── logic_sim/
│   ├── backend.py       # the one file the interface uses to reach the engine
│   ├── mock_backend.py  # sample data used during development (switched off)
│   ├── parsing/         # AST format and truth table
│   ├── circuit/         # builder.py, layout.py, simulation.py
│   └── ui/              # app.py, builder.py (smart mode), shapes.py
├── tests/               # automated tests
└── docs/                # architecture and data formats
```

## Known limitations

- The drawing area has a fixed size, so large circuits look crowded.
- There is no limit on the number of variables, and the truth table doubles with
  each new one.
- Constants are not properly supported: `A OR 1` is rejected, but `A AND 1` is
  accepted because it simplifies to `A`.
- The symbol buttons do not handle `<->` correctly: using Backspace or a button
  after typing it splits the symbol. Typing the expression works.
- There is no general distributive law, and repeated groups of gates are not shared.

## More documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Data formats](docs/CONTRACTS.md)
- [Contributing guide](CONTRIBUTING.md)
