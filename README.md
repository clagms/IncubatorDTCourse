# Incubator Digital Twin Course

This repository contains the practical materials for the Digital Twin Engineering course. You build a digital twin for a temperature-controlled incubator, from messaging and data logging through modelling, calibration, monitoring, and 3D visualisation.

Start with the [course activities index](#course-organization-and-activities-index) and work through the modules in order. Later activities reuse scripts, models, and services from earlier modules.

## Contents
- [Incubator Digital Twin Course](#incubator-digital-twin-course)
   - [Contents](#contents)
   - [Questions and Issues](#questions-and-issues)
   - [Pre-Requisites](#pre-requisites)
      - [Git](#git)
      - [Python](#python)
      - [VSCode](#vscode)
      - [Jupyter](#jupyter)
      - [Jupyter VSCode Extension](#jupyter-vscode-extension)
      - [Docker](#docker)
      - [RabbitMQ](#rabbitmq)
      - [InfluxDB](#influxdb)
   - [Course Organization and Activities Index](#course-organization-and-activities-index)
   - [Repository Maintenance](#repository-maintenance)
   - [Frequently Asked Questions](#frequently-asked-questions)
      - [Example question](#example-question)

## Questions and Issues

If you encounter any problem, or have any questions, follow the steps:
1. Consult the [Frequently Asked Questions](#frequently-asked-questions).
2. Check if there are closed or open [issues](https://github.com/clagms/IncubatorDTCourse/issues)
3. Open an issue.
4. Contact [Claudio](mailto:claudio.gomes@ece.au.dk) who is the course responsible.

## Pre-Requisites

We assume the reader is familiar with the following tools (material are provided below for tutorials, but we recommend the reader to search the web for the latest information):
1. Git
2. Python
3. Jupyter
4. VSCode
5. Docker
6. RabbitMQ
7. InfluxDB

### Git

**Installation:**
1. Depending on your platform, you may have to install the git binary, and then a git graphical user interface.
2. The git binary can be obtained here, for your platform: https://git-scm.com/
3. The git user interface can be found here: https://git-scm.com/downloads/guis
   1. For windows, we recommend:
      1. https://git-scm.com/downloads/guis
   2. For mac, we recommend: 
      1. https://docs.github.com/en/desktop/installing-and-authenticating-to-github-desktop/installing-github-desktop
   3. For Linux, we recommend:
      1. https://code.visualstudio.com/docs/sourcecontrol/github

**Tutorial:** https://github.com/git-guides

### Python

We will use python as the main programming language for creating the digital twin, due to its wide usage, versatility, and excellent library support.

**Installation:** 
1. Use [Python 3.14](https://www.python.org/) as minimum version. We recommend to install the latest python version, and revert to the suggested version if you face problems.
2. We recommend creating a virtual environment for this repository, where all dependencies will be installed. Run `python -m venv venv` or equivalent to create a virtual environment. All the python commands presented in the documentation assume you've activated the virtual environment.
3. Install the python dependencies declared in the [requirements.txt](requirements.txt) file. Run `pip install -r requirements.txt`

**Tutorial:** 
1. https://docs.python.org/3.14/tutorial/index.html
2. Learn about virtual environments and the pip package manager to install python packages: https://docs.python.org/3.14/tutorial/venv.html

### VSCode

**Installation:** 
1. https://code.visualstudio.com/docs/setup/setup-overview
2. Install the extensions:
   1. [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
   2. [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter) - Running and visualizing Jupyter notebooks
   3. [Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one) - Visualizing the markdown documentation

**Tutorial:** https://code.visualstudio.com/docs/introvideos/basics

### Jupyter

**Installation:** 
1. Install Jupyter notebook following instructions from: https://jupyter.org/install

**Tutorial:** 
1. Skim https://docs.jupyter.org/en/latest/
2. Learn about the Jupyter notebook, which is the interface we recommend for editing jupyter notebooks: https://jupyter-notebook.readthedocs.io/en/latest/

### Jupyter VSCode Extension

**Installation:** 
1. https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter

**Tutorial:** 
1. Read the documentation in https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter
2. If the extension is installed, you should be able to open the notebooks in this repository using VSCode, and interact with them.

### Docker

**Installation:** https://www.docker.com/products/docker-desktop/

**Tutorial:**
1. Start on the materials under [0-Pre-requisites](0-Pre-requisites)
2. Complement them with https://docker-curriculum.com/

### RabbitMQ

**Installation:** Not needed, since we will configure and run a rabbitmq server using docker.

**Tutorial:** 
1. Start on the materials under [0-Pre-requisites](0-Pre-requisites)
1. Complement them with the python tutorials in https://www.rabbitmq.com/tutorials 

### InfluxDB

**Installation:** Not needed, since we will configure and run an influxdb server using docker.

**Tutorial:** 
1. Start on the materials under [0-Pre-requisites](0-Pre-requisites)
2. Complement them with https://docs.influxdata.com/influxdb/v2/get-started/

## Course Organization and Activities Index

Start with the [terminal and process tutorial](0-Pre-requisites/0-TerminalAndProcesses.md) and [Git setup notebook](0-Pre-requisites/1-Git.ipynb). The Git notebook shows how to initialise the `incubator_dt` submodule, which supplies the [reference implementation](incubator_dt) and experimental data used in the course. Work through each module's Jupyter notebooks or HTML tutorials in filename order.

| Module | What you do |
| --- | --- |
| [0. Prerequisites](0-Pre-requisites) | Practise using the terminal and Git, run containers with Docker, exchange messages with RabbitMQ, and write and query time-series data in InfluxDB. |
| [1. Incubator services](1-Incubator-Service) | Build a request–reply average service, subscribe to temperature readings to calculate a moving average, and use deviations from that average to trigger reconfiguration of the physical twin. |
| [2. Controller modelling](2-Controller-Modelling) | Model a temperature controller as a state machine, simulate it step by step using an FMI-style interface, and deploy it as a service. |
| [3. Physics modelling](3-Physics-Modelling) | Simulate the incubator's thermal dynamics with ordinary differential equations, train a PyTorch model to predict temperature, and deploy a service that compares predictions with measurements. |
| [4. Calibration](4-Calibration) | Practise least-squares fitting for algebraic and differential equation models, then estimate thermal model parameters from a heating and cooling experiment. |
| [5. Physical twin emulator](5-IncubatorPTEmulator) | Deploy the calibrated thermal model as an incubator emulator and build a service that records its data in InfluxDB. |
| [6. Putting it all together](6-PuttingItAllTogether) | Run the emulator, controller, and supporting services together as an incubator digital twin on your computer. |
| [7. Software sensing](7-SoftwareSensing) | Estimate the incubator's internal state from measurements using Kalman and particle filters. An advanced exercise uses a neural network to estimate heater temperature. |
| [8. Monitoring](8-Monitoring) | Query incubator readings from InfluxDB, check controller behaviour against a Signal Temporal Logic specification, and record the resulting robustness scores. |
| [9. Visualisation](9-Visualisation) | Follow three HTML tutorials to build a 3D incubator in Godot and turn it into a digital shadow that displays live temperature and actuator state using RabbitMQ messages. |

## Repository Maintenance

1. Ensure that documentation links are not broken. 
   1. Use for example, [markdown-link-check](https://github.com/tcort/markdown-link-check) to check all md files for broken links:
      ```powershell
      Get-ChildItem -Include *.md -Recurse | Foreach {markdown-link-check --config .\markdown_link_check_config.json $_.fullname}
      ```
   2. If relevant, regenerate the [Table of Contents](#contents), either by hand or (recommended) using [Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one) or some other utility.
2. Run notebooks and check that there are no errors:
   ```powershell
    run_tests.ps1
   ```

## Frequently Asked Questions

### Example question


