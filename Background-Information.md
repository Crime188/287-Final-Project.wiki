# Background Information

The project is organized into multiple modules, each placed in its own file. The main file, `FINAL_PROJECT.v`, contains a finite state machine (FSM) that manages the game flow by processing the different modules. The FSM sends an enable signal to each module, waits for the "done" signal, and then moves to the next module.

The system uses modular design principles, where each functionality is separated within its module. This was done so that it is easier to test and extend the design in the future.
