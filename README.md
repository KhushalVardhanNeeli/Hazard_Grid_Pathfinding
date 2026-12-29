# Hazard Grid Pathfinding

An agent has four lives and a map showing water, volcanoes, and walls. A short route through a hazard can cost a life, while a detour costs time. The Python solver ranks routes by dividing total time plus turns by the number of lives left.

## Watch a run

Open the [simulation GIF](src/oracle_simulation.gif) to see the route, jumps, and damage events. Then read [agent.py](src/agent.py) to see how a priority queue orders the search.

## Run locally

```sh
python -m pip install -r requirements.txt
cd src
python main.py
```

[grid_gen.py](src/grid_gen.py) builds the board and [visualizer.py](src/visualizer.py) draws the route.

## Credits

This is a fork of a team project by Anurag Padhy, Khushal Vardhan Neeli, and Harshit Verma. [Upstream project](https://github.com/anuragPadhy205/CSF407_2025_2023A3PS0301H)
