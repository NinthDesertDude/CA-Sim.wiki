## Expanding on this experiment
There are many varieties of automata that aren't considered in this implementation at all. Here are some ideas:
- Allow for totalistic rulesets in 1-D automata, where the value of the current cell depends on the total states (as a number) of its neighbors.
- Allow for temporal rulesets in 1-D and 2-D automata, where the value of the current cell depends on the values of the older cell or neighbors.
- Allow for a larger Moore's neighborhood in 1-D and 2-D automata so directional, totalistic, and temporal rulesets can be made more complex.
- Create 1-D and 2-D automata with a different topology such that cells have more/fewer neighbors, like a triangle or hexagon grid.
- Allow for more than two states in 1-D and 2-D automata.
- Implement saving and loading rules as text, and saving/loading the list of cell states for an automaton.
- Keep temporal lists of cell values (perhaps by making the current value the most recent value in a list).
- Implement a Von Neumann neighborhood and Moore neighborhoods > 1.
- Make it possible to implement WireWorld, Immigration Game / Rainbow Game of Life, and Cyclic automata
- Allow the starting direction of ants to be set and have more ants that turn diagonals.
- Implement Patterson's Worms.