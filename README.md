# RegressionProject

RegressionProject is a statistical visualization tool developed as a collaborative university assignment. The application allows users to plot experimental data points and fit them with various regression models using mathematical algorithms such as the least squares method.

## Features

### Statistical Analysis
* **Linear Regression:** Calculates parameters $a$ and $b$ along with uncertainty estimates ($s_a, s_b$) and the $R^2$ coefficient.
* **Orthogonal Regression:** Implements line fitting for datasets where both variables are subject to measurement error.
* **Exponential Regression:** Provides non-linear fitting capabilities for exponential growth or decay models.
* **Error Bars:** Displays vertical bars to represent the uncertainty of experimental Y-values on the chart.

### Data Management
* **Flexible Data Input:** Supports loading data from text files (.txt, .csv, .dat) or manual coordinate entry via a dedicated dialog.
* **Multiple Datasets:** Includes functionality to manage, select, and display several independent data series on a shared coordinate system.

### Visualization and Interface
* **Plot Customization:** Users can modify background colors, point colors, and point shapes, including circles, squares, and crosses.
* **Point Scaling:** Adjustable point size via a slider interface.
* **Dynamic Scaling:** Features manual zoom sliders for the X and Y axes as well as an automated scaling function to fit all data points within the view.
* **Interactive Parameters Box:** Provides a movable information box on the panel that displays calculated regression results and statistical metrics.

### Output and Export
* **Image Export:** Enables saving the generated chart as a PNG or BMP image file.
* **Clipboard Integration:** Offers an option to copy the chart bitmap directly to the system clipboard.
* **Printing Support:** Includes a dedicated printing interface to generate physical copies of the plots.

## Technical Stack
* **Programming Language:** C++
* **Graphical Library:** wxWidgets
* **Development Environment:** Visual Studio

## Installation and Build
1. Clone this repository to your local machine.
2. Open the `RegressionProject.sln` file using Microsoft Visual Studio.
3. Ensure that the **wxWidgets** library is correctly linked in the project properties.
4. Build the solution using the **Release** or **Debug** configuration.
5. Run the generated executable.

## Project Context
This software was developed as a group project for a university course on graphical user interfaces. It was designed to meet a specific technical specification requiring advanced data analysis, GUI event handling, and cross-platform compatibility through the wxWidgets framework.