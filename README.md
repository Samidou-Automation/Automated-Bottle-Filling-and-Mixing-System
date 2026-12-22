# Automated Bottle Filling and Mixing System

An industrial automation project developed using **Siemens TIA Portal, S7-1200 PLC and WinCC HMI**. The system automates beverage production through ingredient dosing, mixing, bottle transportation, and filling.

## Project Overview

This project focuses on the automation of a small-scale beverage production process.

The system combines PLC programming and HMI supervision to control the different stages of production, manage beverage recipes, and configure bottle filling parameters.

## HMI Operating Screen

The following image shows the main HMI interface developed using WinCC for monitoring and controlling the automated production process.

![Automated Bottle Filling and Mixing System - HMI](Operating_Screen.webp)

## System Features

- **Automatic Dosing:** Controlled dosing of water, sugar, and juice concentrate.
- **Mixing Process:** Automatic mixing of ingredients to obtain homogeneous beverages.
- **Bottle Transportation:** Conveyor belt control for bottle positioning.
- **Automatic Filling:** Controlled bottle filling according to predefined parameters.
- **Recipe Management:** Configuration of different beverage recipes and bottle types.
- **HMI Supervision:** Monitoring and controlling the production process through an HMI interface.

## Technologies Used

| Component | Technology |
|---|---|
| PLC | Siemens S7-1200 – CPU 1214C |
| Programming Software | Siemens TIA Portal |
| HMI Software | WinCC |
| Programming Language | Ladder Logic (LAD) |
| Simulation | PLCSIM / HMI Runtime |

## Production Process

The automated production process consists of the following stages:

1. Start the production system.
2. Dose water, sugar, and concentrate according to the selected recipe.
3. Activate the mixer to homogenize the ingredients.
4. Transport empty bottles using the conveyor belt.
5. Position bottles under the filling station.
6. Fill bottles according to the selected bottle configuration.
7. Count the filled bottles and stop when the target quantity is reached.

## Project Download

The complete TIA Portal project is available in the following archive:

Bottle_Filling_Mixing_System.rar

Download the compressed project archive and extract it using WinRAR.

Open the extracted project with a compatible version of Siemens TIA Portal.

## How to Use

1. Download the project archive from this repository.
2. Extract the archive using WinRAR.
3. Open the project in Siemens TIA Portal.
4. Check the PLC and HMI configurations.
5. Download the program to a compatible PLC or use simulation if supported.
6. Start the HMI Runtime to supervise the process.

## Open Source

This project is shared for educational and learning purposes.

Contributions, suggestions, and improvements are welcome.

## Author

**Abdessamad Fardeheb**

Industrial Automation | PLC Programming | HMI & SCADA

GitHub: [@Samidou-Automation](https://github.com/Samidou-Automation)

## License

This project is distributed under the MIT License. See the `LICENSE` file for details.