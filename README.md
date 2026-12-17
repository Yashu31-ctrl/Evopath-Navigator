Evopath-Navigator

Evolutionary path-planning system that generates optimized, collision-free robot trajectories in 2D and 3D obstacle environments.

## Overview
EvoPath-Navigator solves the robot route-planning problem with a genetic algorithm. Instead of exhaustively searching every possible path, it evolves a population of candidate routes over successive generations until it converges on a short route that avoids every obstacle.

## How it works
Each candidate route is a sequence of waypoints between a fixed start and goal. Every generation runs a four-stage evolutionary cycle:

1. Fitness evaluation – each route is scored by its total length plus a heavy penalty for every obstacle collision.
2. Tournament selection – the better of several randomly chosen routes becomes a parent.
3. Crossover – two parent routes are combined to produce a new route.
4. Mutation – small random changes to waypoints preserve diversity and avoid premature convergence.

The best routes (elitism) are carried unchanged into the next generation.

## Features
- 2D (circular obstacles) and 3D (spherical obstacles) environments
- Configurable population size, number of waypoints, generations and mutation settings
- Reproducible runs through a random seed
- Visualization of the final route and the fitness curve over generations

## Tech stack
Python, NumPy, Matplotlib

## Getting started
```bash
git clone https://github.com/Yashu31-ctrl/EvoPath-Navigator.git
cd EvoPath-Navigator
pip install -r requirements.txt

python main.py --plot              # 2D world  -> route_2d.png
python main.py --dim 3 --plot      # 3D world  -> route_3d.png
python main.py --seed 5 --generations 500
```

## Project structure
```
EvoPath-Navigator/
├── main.py            # genetic algorithm, collision checks, plotting
├── requirements.txt
└── README.md
```

## Possible improvements
- Moving or irregularly shaped obstacles
- Path smoothing and kinematic constraints
- Comparison with A* and RRT planners

