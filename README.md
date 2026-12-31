<a name="readme-top"></a>

<div align="center">
  <img src="images/pearl-logo.png" alt="PEARL logo" height="200">

  <h3 align="center">PearlLab</h3>
  <p align="center">
    A visual lab for finding out why one reinforcement learning agent is better than another
    <br />
    <a href="#getting-started"><strong>Get started</strong></a>
    <br />
    <br />
    <a href="#features">Features</a>
    ·
    <a href="#images">Images</a>
    ·
    <a href="https://github.com/P-E-A-R-L/pypearl">Python library</a>
  </p>
</div>

## Table of Contents
<ol>
<li>
    <a href="#about-the-project">About The Project</a>
    <ul>
        <li><a href="#features">Features</a></li>
        <li><a href="#built-with">Built With</a></li>
    </ul>
</li>
<li><a href="#how-it-works">How It Works</a></li>
<li><a href="#getting-started">Getting Started</a></li>
<li><a href="#using-pearllab">Using PearlLab</a></li>
<li><a href="#images">Images</a></li>
<li><a href="#project-structure">Project Structure</a></li>
<li><a href="#team">Team</a></li>
</ol>

## About The Project

Reinforcement learning agents are usually compared by their total reward. But two agents with the same reward can behave very differently, and one of them may be exploiting the reward instead of solving the task.

PEARL compares trained agents by *explaining* them. It uses explainability methods such as SHAP and LIME to score what each agent pays attention to when it acts. PearlLab is its desktop app: you connect agents, environments and methods in a graph, then watch and score them side by side.

<p align="center">
  <img src="images/preview.png" alt="Two Lunar Lander agents running side by side, each with its explainability score" width="100%">
  <br />
  <sub>The same agent after 500 and 2000 episodes of training, scored with SHAP on Lunar Lander</sub>
</p>

This was our graduation project at the Computer Engineering department, Cairo University (2025), sponsored by Ericsson.

### Features

* **Visual pipelines**: build agents, environments and methods by connecting nodes, with your own Python classes and functions
* **Side-by-side runs**: play, pause, step or reset several agents at once, each on its own thread
* **Explainability methods**: SHAP and LIME for both images and tabular data, and policy stability
* **Two ways to score**: by the explainability methods, each with its own weight, or by the plain reward
* **Stress testing**: let every agent act on its own, or make them all follow the best agent, the worst agent or random actions
* **Inspector**: live scores and charts per agent, manual actions, and editable Python variables

### Built With

![C++](https://img.shields.io/badge/C++20-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-5586A4?style=for-the-badge&logo=opengl&logoColor=white)

The interface uses [Dear ImGui](https://github.com/ocornut/imgui) and [imgui-node-editor](https://github.com/thedmd/imgui-node-editor), and talks to Python through [pybind11](https://github.com/pybind/pybind11).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## How It Works

<p align="center">
  <img src="images/architecture.png" alt="PearlLab architecture: the UI renderer, the agents pool and the Python backend" width="85%">
</p>

* **UI renderer**: the windows you work in, such as the pipeline graph, recipes, preview, inspector and logger
* **Python backend**: loads your Python files, finds their classes and functions, and wraps them so that C++ can use them
* **Agents pool**: gives every agent its own worker thread, so the interface stays responsive while they run

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

PearlLab runs on macOS and Linux, or on Windows through WSL. You need CMake 3.28 or newer and a C++20 compiler.

1. Install the dependencies. On Ubuntu:

    ```sh
    sudo apt install build-essential cmake python3-dev python3-venv python3-yaml \
        libboost-all-dev pybind11-dev libglfw3-dev libgl-dev libyaml-cpp-dev
    ```

2. Clone the repository and create a Python environment:

    ```sh
    git clone https://github.com/P-E-A-R-L/PearlLab.git
    cd PearlLab
    python3 -m venv .venv
    source .venv/bin/activate
    pip install -r py/pearl/requirements.txt
    ```

3. Create a file named `.env.local` that tells PearlLab where that environment is:

    ```sh
    echo "VENV_PATH=$PWD/.venv" > .env.local
    ```

4. Build and run it from the repository's root folder:

    ```sh
    cmake -S . -B build
    cmake --build build --target PearlLab
    ./build/PearlLab
    ```

For more details, see the [installation guide](docs/INSTALLATION.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Using PearlLab

1. Choose **Open Project** and pick a folder. `projects/lunar_landing` and `projects/assault` are ready examples.
2. Load your Python files with **File > Load Module**. Their classes and functions appear in the **Objects** window.
3. Drag them into the **Pipeline Graph** and connect them. End each chain with an **Agent**, **Environment** or **Method** node, then press **Build**.
4. Drag the results from **Recipes** into the **Pipeline** window, choose an environment, and press **Start Experiment**.
5. Watch the agents in **Preview**, and open one in the **Inspector** for details.

To add your own parts, extend the base classes in `py/pearl`: `RLAgent`, `RLEnvironment`, `ExplainabilityMethod` or `Mask`. The [API reference](docs/API.md) and the [examples](docs/EXAMPLES.md) show how.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Images

<table>
<tr>
<td align="center" width="50%">
<img src="images/pearllab.png" alt="The main window, with the pipeline graph of the Lunar Lander example" width="100%"><br /><sub>The main window, with the pipeline graph of the Lunar Lander example</sub>
</td>
<td align="center" width="50%">
<img src="images/pipeline.png" alt="Building the SHAP and LIME methods as a graph" width="100%"><br /><sub>Building the SHAP and LIME methods as a graph</sub>
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="images/shap.png" alt="SHAP: how much each input affected the decision" width="100%"><br /><sub>SHAP: how much each input affected the decision</sub>
</td>
<td align="center" width="50%">
<img src="images/assault_lime.png" alt="LIME on two Atari Assault agents, after 15M and 5M steps" width="100%"><br /><sub>LIME on two Atari Assault agents, after 15M and 5M steps</sub>
</td>
</tr>
</table>

<p align="center">
  <img src="images/inspector.png" alt="The inspector" width="60%">
  <br />
  <sub>The inspector, with live scores and manual actions for each agent</sub>
</p>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Project Structure

```
PearlLab/
├── src/
│   ├── launcher.cpp      # Project launcher and entry point
│   ├── application.cpp   # The main application
│   ├── backend/          # The C++ and Python bridge
│   └── ui/               # Windows, node editor and agents pool
├── py/
│   ├── pearl/            # The PEARL library: agents, environments, methods, masks
│   └── experiments/      # Trained agents and training scripts
├── projects/             # Example projects
├── docs/                 # Detailed documentation
├── libs/                 # Third-party libraries
└── config.yaml           # Window size and Python environment
```

For a longer read, see the [overview](docs/OVERVIEW.md) and the [architecture guide](docs/ARCHITECTURE.md).

The standalone library is in [pypearl](https://github.com/P-E-A-R-L/pypearl). It also has LMUT (Linear Model U-Trees), which doesn't work inside PearlLab yet.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Team

<table>
<tr>

<td align="center">
<a href="https://github.com/AbdoWise-z" target="_blank">
<img src="https://avatars.githubusercontent.com/u/82497296?v=4" width="150px;" alt="Avatar" style="border-radius: 50%;"/><br /><sub><b>Abdelrahman Mahmoud</b></sub><br/></a>
</td>

<td align="center">
<a href="https://github.com/MoSobhy01" target="_blank">
<img src="https://avatars.githubusercontent.com/u/94849658?v=4" width="150px;" alt="Avatar" style="border-radius: 50%;"/><br /><sub><b>Mahmoud Sobhy</b></sub><br/></a>
</td>

<td align="center">
<a href="https://github.com/YoussefMoRabie" target="_blank">
<img src="https://avatars.githubusercontent.com/u/78663127?v=4" width="150px;" alt="Avatar" style="border-radius: 50%;"/><br /><sub><b>Youssef Rabie</b></sub><br/></a>
</td>

<td align="center">
<a href="https://github.com/Youssef-Hagag" target="_blank">
<img src="https://avatars.githubusercontent.com/u/94843229?v=4" width="150px;" alt="Avatar" style="border-radius: 50%;"/><br /><sub><b>Youssef Hagag</b></sub><br/></a>
</td>

</tr>
</table>

Supervised by Dr. Mostafa Mahmoud.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
