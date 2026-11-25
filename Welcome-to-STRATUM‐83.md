**Classic Games. Real Algorithms.**

STRATUM-83 is an offline Java desktop application for exploring classical computer algorithms through interactive games.

The idea is simple: play against the computer, understand how it makes decisions, and discover the algorithms behind each challenge.

## Games

### Grid Zero
Play X against the computer in a classic 3×3 strategy game. The computer uses Minimax with alpha-beta pruning to evaluate possible moves.

### Labyrinth
Navigate a challenging maze using the arrow keys. Fog of war limits what you can see, revealing the environment as you explore.

Reach the exit to compare your route with the computer's A* shortest path.

## Algorithms

The application includes a separate Algorithms view explaining:

- Minimax and alpha-beta pruning
- Randomized depth-first maze generation
- A* search
- Breadth-first search
- Dijkstra's algorithm
- Line of sight and fog of war

## Getting Started

STRATUM-83 requires Java 21 and Maven.

```powershell
mvn clean test
mvn javafx:run
```

Windows launch and test scripts are also included.

## Source Code

[[STRATUM-83 on GitHub](https://github.com/elisseosmav/stratum-83)](https://github.com/elisseosmav/stratum-83)

Licensed under Apache License 2.0.