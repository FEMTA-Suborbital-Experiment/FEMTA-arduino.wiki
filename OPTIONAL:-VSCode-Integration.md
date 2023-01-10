## Introduction

Recently, I started seeing how I could work with the Arduino through Visual Studio Code. The Arduino IDE lacks linting and Intellisense, which I think are essential for improving programming efficiency. In the Fall 2022 semester, my workflow has been to work in a disjoint Arduino folder, with all the sketches found in its root directory. With some experience in working multiple modules that are imported throughout the project, the current workflow is a little cumbersome to work with, especially when it comes to pushing code with consistent directories. Thus, after some reading, I've decided to try to move my Arduino development environment over to Visual Studio Code, which should offer additional features to improve my current workflow. 

This page will mostly document what I have done to set that up and partially serve as a tutorial for other members who are interested in transforming their workflow from the Arduino IDE. 

## Quick Start
Clone this repository and switch over to the `dev/flight-sim` branch. This includes my current configuration for working with the Arduino VSCode. Feel free to make any modifications to the `settings.json` and `c_cpp_properties.json` file. The `.gitignore` file will ensure that your pushes modify the template settings. 

Other than Visual Studio Code and C++ support, you will need to install the Arduino extension from Microsoft.  