# ECOSense Utils
A collection of utility tools for ECOSense projects.

## Finite State Machine (FSM)
The FSM module contains the description of the Finite State Machine implemented in ECOSense projects. It defines the states, transitions, and actions that govern the behavior of the system.
The description is written in dot language, which can be visualized using graph visualization tools like Graphviz.
More documentation about dot language and Graphviz can be found bellow:
- [Dot Language Documentation](https://graphviz.org/doc/info/lang.html)
- [Graphviz Official Website](https://graphviz.org/)

Main FSM file: `fsm/fsm_ecosense.dot`
Other files are details about specific parts of the FSM.

### Commands for outputting FSM diagrams
To generate visual representations of the FSM, you can use the following commands with Graphviz:
```bash
dot -Tsvg fsm_ecosense.dot -o fsm_ecosense.svg
```
You can also install a VSCode extension for rendering dot files directly within the editor. 