# Disaster Evacuation Simulation Using A\* Pathfinding

## Project Overview

This project presents a Python-based disaster evacuation simulation that models the movement of people through a building during an emergency. It uses the A\* pathfinding algorithm to calculate evacuation routes while considering obstacles and crowd congestion.

The simulation represents three categories of people: calm, panicked, and assisted individuals. Each category is assigned a different movement speed to represent variations in evacuation behaviour.


## Simulation Visualizations

### Building Layout
![Building Layout](images/building_layout.png)

### Evacuation Simulation
![Evacuation Simulation](images/evacuation_simulation.png)


## Project Presentation

A PowerPoint presentation explaining the project, simulation methodology, A* pathfinding approach, and results.

[View / Download Project Presentation](presentation/Disaster_Evacuation_Presentation.pptx)


## Key Features

- **Grid-Based Building Environment:** A 45 × 65 grid representing a building layout with walls, internal partitions, obstacles, and multiple exits.
- **Different Agent Categories:** Simulates calm, panicked, and assisted individuals.
- *A Pathfinding:*\* Calculates routes from agent positions towards available exits.
- **Congestion-Aware Routing:** Incorporates the number of people occupying a grid cell into the path cost.
- **Dynamic Evacuation:** Agents move through the building and are removed from the simulation after reaching an exit.
- **Animated Visualization:** Displays agent movement and evacuation progress.
- **Simulation Metrics:** Shows remaining agents, category counts, panic ratio, average congestion, maximum congestion, and simulation time steps.

## Methodology

1. **Environment Creation:** A grid-based building layout is generated with walls, corridors, obstacles, and exit locations.
2. **Agent Initialization:** Users specify the number of calm, panicked, and assisted individuals.
3. **Pathfinding:** The A\* algorithm identifies routes towards exits while accounting for congestion.
4. **Movement Simulation:** Agents move according to their assigned speed.
5. **Visualization and Analysis:** Matplotlib animation displays evacuation progress and simulation metrics.

## Technologies Used

- Python
- NumPy
- Matplotlib
- IPython
- A\* Search Algorithm

## Installation and Execution

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Disaster-Evacuation-Simulation.git
```

Navigate to the project directory:

```bash
cd Disaster-Evacuation-Simulation
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open the notebook using Jupyter:

```bash
jupyter notebook
```

Run `Disaster_Evacuation_Simulation.ipynb` and enter the number of individuals in each category when prompted.

## Limitations

- The simulation uses a simplified grid-based representation of a building.
- Movement behaviour is represented using fixed category-based speeds.
- The congestion model is based on the number of agents occupying grid cells.
- The simulation is a simplified computational model and does not represent all real-world emergency conditions.

## Future Improvements

- Incorporate dynamic panic propagation.
- Introduce more realistic crowd movement models.
- Compare evacuation efficiency under different building layouts.
- Analyse evacuation time under different population distributions.

## Disclaimer

This project is developed for academic and educational purposes. It is not intended to be used as a real-world emergency evacuation planning system.
