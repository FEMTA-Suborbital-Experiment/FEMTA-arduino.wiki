## Introduction
Welcome to the FEMTA Avionics subteam! The avionics component of FEMTA is tasked with controlling and monitoring the FEMTA experiments from the point of launch to the point of touchdown. How the FEMTA hardware will determine its state under the New Shepherd's flight profile and change the states of other subcomponents within the assembly at the appropriate flight state serves as the overarching problem that will challenge avionics team. 

In prior semesters, we have proposed and partially implemented a solution to the state estimation problem, though in different ways (see the Fall 2022 Technical Report for a brief history on methods the avionics team used in the past). Facing a Summer 2023 deadline, we are moving into a simpler, Arduino-based system to determine the flight state of the FEMTA hardware. This will require some familiarity (or review) of the Arduino microcontroller and some C++. The latter requirement will be up to you; the former requirement, we will present shortly.

This page serves as a tutorial to help familiarize and prepare new members interested in FEMTA Avionics component of the team. This page and further subpages are all structured in the following matter:

* Requirements
* Installing Arduino Libraries
* Hands-On: I2C code
* Resources

Hopefully, the above topics will cover the majority of the expected workflow for the avionics team. If you have any questions or concerns regarding this wiki article, you can post an issue about it on Github, through a Slack DM, or a direct email to the author (valdez24@purdue.edu).

Without further ado, let's get started with the onboarding!

## Requirements
Optional requirements are affixed with *
### Software
* Arduino IDE
* An external editor with Intellisense*

### Hardware
* Adalogger Feather M0 or equivalent microcontroller with a SAMD21 chip (Arduino Zero)
* At least one Arduino microcontrollers
* Sensors with an I2C protocol*

## Arduino Libraries

## Hands-On Example: I^2C between Two Arduinos

## Resources