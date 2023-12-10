## Introduction

The Arduino IDE lacks Intellisense, which I think are essential for improving programming efficiency. In the Fall 2022 semester, my workflow has been to work in a disjoint Arduino folder, with all the sketches found in its root directory. With some experience in working multiple modules that are imported throughout the project, the current workflow is a little cumbersome to work with, especially when it comes to pushing code with consistent directories. Thus, after some reading, I've decided to try to move my Arduino development environment over to Visual Studio Code, which should offer additional features to improve my current workflow. 

This page will mostly document what I have done to set that up and partially serve as a tutorial for other members who are interested in transforming their workflow from the Arduino IDE. 

## Note

This article assumes that the user works in a Windows environment.

## Quick Start

In the software folder, the main repository already includes a .vscode folder, although there are some configurations within it that must be changed to point to your system (c_cpp_properties.json, for instance). 

Other than Visual Studio Code and C++ support, you will need to install the Arduino extension from Microsoft. You may also have to download arduino-cli to manage sketch compilation.

In VSCode, you will need to target the sketch file to point to a sketch. This is unlike the Arduino IDE, which already does it for you. However, it is not that hard to change the sketch.

1. Hit `Ctrl/Cmd+Shift+P` 
2. Type 'select sketch' until it shows up in the search suggestions. Hit enter,
3. Type the name of the sketch you want to analyze/upload. 
4. Click on the sketch to target the sketch file.

Once you have targeted your sketch, try to upload a sketch into your Arduino and see if you are able to get it working (a simple Serial print or an LED blink should suffice).

## Setup
For reference, I used the following tutorials to help with setting up Arduino support with VSCode:
https://medium.com/home-wireless/use-visual-studio-code-for-arduino-2d0cf4c1760b
https://nortronics.com.au/setting-up-visual-studio-code-for-arduino-programming/

I noticed a few issues when I went through these tutorials; one of them was that my linting seemed to not be working (e.g. the red squiggly lines weren't showing up on missing semicolons). You may have to do further debugging on your own. If you are able to develop a robust process to transition from Arduino IDE to VSCode, make a new wiki page and document!