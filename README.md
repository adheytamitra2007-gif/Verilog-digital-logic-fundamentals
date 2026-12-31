# Digital Logic Design Using Verilog HDL

A beginner-friendly Verilog HDL project covering the six tasks in the assignment:
`reg` variables, integer arithmetic, `wire` and `assign`, Verilog tasks and data
types, an OR gate, and a Boolean-expression design with exhaustive verification.

## Project structure

```text
verilog-digital-logic-fundamentals/
├── rtl/
│   ├── task1_reg_demo.v
│   ├── task2_integer_addition.v
│   ├── task3_and_gate.v
│   ├── task4_data_types_task.v
│   ├── task5_or_gate.v
│   └── task6_boolean_design.v
├── tb/
│   ├── tb_task5_or_gate.v
│   └── tb_task6_boolean_design.v
├── docs/
│   ├── task6_truth_table.md
│   └── task6_logic_diagram.md
└── README.md
```

## Requirements

- Icarus Verilog (`iverilog`) for compiling and running simulations
- GTKWave (optional) for viewing VCD waveforms

## Tasks 1–5: run the demonstrations

Each of Tasks 1–5 is a self-contained simulation module. Compile and run one at a time:

```bash
iverilog -g2012 -s task1_reg_demo -o task1.out rtl/task1_reg_demo.v
vvp task1.out

iverilog -g2012 -s task2_integer_addition -o task2.out rtl/task2_integer_addition.v
vvp task2.out

iverilog -g2012 -s task3_and_gate_demo -o task3.out rtl/task3_and_gate.v
vvp task3.out

iverilog -g2012 -s task4_data_types_demo -o task4.out rtl/task4_data_types_task.v
vvp task4.out

iverilog -g2012 -s tb_task5_or_gate -o task5.out rtl/task5_or_gate.v tb/tb_task5_or_gate.v
vvp task5.out
```

## Task 6: Boolean expression design and verification

**Expression transcribed from the assignment:** `F = ABC + CA`

Here, `+` means OR and multiplication/adjacency means AND:

```verilog
assign F = (A & B & C) | (C & A);
```

Using the absorption law, `X + XY = X`, with `X = AC`:

```text
F = ABC + AC
  = AC(B + 1)
  = AC
```

The RTL keeps the original expression, while the testbench checks all eight
possible input combinations against the simplified result.

Run:

```bash
iverilog -g2012 -o task6.out rtl/task6_boolean_design.v tb/tb_task6_boolean_design.v
vvp task6.out
```

The testbench writes `task6_waveform.vcd` in the current working directory.
Open it with GTKWave:

```bash
gtkwave task6_waveform.vcd
```

## Expected Task 6 result

The output is HIGH only when both `A` and `C` are HIGH. Input `B` does not
change the result. The testbench prints PASS for each of the eight combinations
and a final PASS message if no mismatch is found.

## GitHub upload

1. Create a new GitHub repository.
2. Suggested repository name: `verilog-digital-logic-fundamentals`
3. Suggested description: `Verilog HDL fundamentals: data types, arithmetic, logic gates, Boolean design, testbenches and waveform verification.`
4. Extract this ZIP file and upload the project folders and README to the repository.
5. Commit the files with a message such as `Add Verilog digital logic fundamentals project`.

## Notes

- The code uses Verilog syntax and is compatible with Icarus Verilog.
- Run each demonstration separately because each has its own simulation entry point.
- The waveform is generated when the Task 6 testbench is run; it is not a
  pre-recorded waveform.
- The assignment image appears to show `ABC + CA`. If the intended expression
  contains an overbar (complement) on any variable, update the RTL and truth
  table to match the original notation.
