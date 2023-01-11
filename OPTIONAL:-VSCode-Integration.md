## Introduction

Recently, I started seeing how I could work with the Arduino through Visual Studio Code. The Arduino IDE lacks linting and Intellisense, which I think are essential for improving programming efficiency. In the Fall 2022 semester, my workflow has been to work in a disjoint Arduino folder, with all the sketches found in its root directory. With some experience in working multiple modules that are imported throughout the project, the current workflow is a little cumbersome to work with, especially when it comes to pushing code with consistent directories. Thus, after some reading, I've decided to try to move my Arduino development environment over to Visual Studio Code, which should offer additional features to improve my current workflow. 

This page will mostly document what I have done to set that up and partially serve as a tutorial for other members who are interested in transforming their workflow from the Arduino IDE. 

## Quick Start
Clone this repository and switch over to the `dev/flight-sim` branch. This includes my current configuration for working with the Arduino VSCode. Feel free to make any modifications to the `settings.json` and `c_cpp_properties.json` file. The `.gitignore` file will ensure that your pushes modify the template settings. 

Other than Visual Studio Code and C++ support, you will need to install the Arduino extension from Microsoft. 

I am not aware of an automatic method to do this, but you will need to target the sketch file in settings.json to point to the file that you want to verify and compile. I think in the future, sketch files will serve as the main.cpp files, so any custom headers that we will need to develop must be located in the same folder as the sketch file.

Once you have targeted your sketch, try to upload a sketch into your Arduino and see if you are able to get it working (a simple Serial print or an LED blink should suffice).

## Setup
For reference, I used the following tutorials to help with setting up Arduino support with VSCode:
https://medium.com/home-wireless/use-visual-studio-code-for-arduino-2d0cf4c1760b
https://nortronics.com.au/setting-up-visual-studio-code-for-arduino-programming/

I noted a few issues once I went through these tutorials; one of them was that my linting seemed to not be working (e.g. the red squiggly lines weren't showing up on missing semicolons).