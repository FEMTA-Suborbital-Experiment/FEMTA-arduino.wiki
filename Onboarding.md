## Introduction
Welcome to the FEMTA Avionics subteam! The avionics component of FEMTA is tasked with controlling and monitoring the FEMTA experiments from the point of launch to the point of touchdown. How the FEMTA hardware will determine its state under the New Shepherd's flight profile and change the states of other subcomponents within the assembly at the appropriate flight state serves as the overarching problem that will challenge avionics team. 

In prior semesters, we have proposed and partially implemented a solution to the state estimation problem, though in different ways (see the Fall 2022 Technical Report for a brief history on methods the avionics team used in the past). Facing a Fall 2024 deadline, we are moving into a simpler, Arduino-based system to determine the flight state of the FEMTA hardware. This will require some familiarity (or review) of the Arduino microcontroller and some C++. The latter requirement will be up to you; the former requirement, we will present shortly.

This page serves as a tutorial to help familiarize and prepare new members interested in FEMTA Avionics component of the team. This page and further subpages are all structured in the following matter:

* Requirements
* Configuring Arduino IDE
* Installing Arduino Libraries
* Hands-On: I2C code
* Resources

The tutorial is mostly structured towards Windows users. Hopefully, the above topics will cover the majority of the expected workflow for the avionics team. If you have any questions or concerns regarding this wiki article, you can post an issue about it on Github, through a Slack DM, or a direct email to the author (valdez24@purdue.edu).

Without further ado, let's get started with the onboarding!

## Requirements
Optional requirements are affixed with *
### Software
* Arduino IDE
* An external editor with Intellisense*
* Github Desktop

### Hardware
* Adalogger Feather M0 or equivalent microcontroller with a SAMD21 chip (Arduino Zero)
* At least one Arduino microcontrollers
* Sensors with an I2C protocol*

## Cloning the Repository
We will run through the Git source control that we use to publish our code to this repository. Before we do that, we need to install Github Desktop. Make sure to get the application that fits your operating system.

We will need to clone this repository to your machine. Copy the link below.

`https://github.com/femta/FEMTASuborbitial.git`

On Github Desktop, you want to go to File > Clone repository, click on the URL tab, and paste the link above.

When that's done, Github Desktop will start to clone the repository over to your computer. Desktop will usually clone your files over to the Github folder in your Documents folder (typically for Windows users). If you navigate through there, you should find all the folders and files from the repository in your machine.

Now let's see how we can upload code onto the repository. On Github Desktop, make sure that the current repository is set to FEMTA-arduino. Go to Branch > New branch, and name it. I would suggest the following naming convention:

`your-name/any-name`

where "your-name" would be your first or last name, and "any-name" would be anything you would call your branch. "test" would be a safe name to use.

When you create your branch, you want to make sure that you source from the main branch. In the future, you may need to source from other branches on the repository, but for the purposes of this tutorial, source from main.

After that, make any file (text file for example) and put it in the examples folder. 

When you look at Github Desktop, there will be an indicator of the new file, under the Changes tab. At the bottom is a summary and a description of what change you have made. All the changes that you make in any folder in the cloned repository will be recorded there. Make more text files, and Git (the backend that Github Desktop runs on) will see it. Make a summary and describe what you did, and click Commit to 'your-name/any-name'. 

All of the changes you make will be under that commit. This is the key aspect of Git's version control system. All changes are made under a commit, and you can choose to undo all those changes by reverting to a previous commit. 

Now to see the text file on this repository, you want to push those commits. That should be found near the Branch drop-down button. If there are no commits to be made, you will need to fetch origin. Otherwise, you can push.

Now when you navigate to your branch of this repository, you will now see the file that you have made in your local repository now in Github's cloud repository of your branch. This should get you up and running with how we usually commit and push our code into this repository.


## Configuring Arduino IDE
The main microcontroller of the FEMTA experiment is a Feather M0 Adalogger from Adafruit. This type of board is not recognized by the Arduino IDE by default, so you will need to install this board; unfortunately, the Feather M0 (and any other Adafruit board) does not seem to exist in the Arduino IDE's Boards Manager. This problem isn't too hard to solve: 

1. Navigate to Preferences (under the File tab)
2. Observe the Additional Boards Manager URLs textbox
3. Add or append (with a comma after a URL) the following link: `https://adafruit.github.io/arduino-board-index/package_adafruit_index.json`
4. Click the save icon which is to the right of the textbox
5. Click OK to save the preferences

Next, we will need to install the boards.

1. Navigate to the Boards Manager (under Tools/Board: .../Boards Manager).
2. Install the latest version of the following libraries
   * Arduino SAMD Boards
   * Arduino AVR Boards
   * Adafruit SAMD Boards

Finally, we need to change the sketchbook folder to point to the repository. 

1. Navigate to Preferences (under the File Tab)
2. Observe the Sketchbook location textbox
3. Click browse, and find the folder corresponding to where you cloned the respository
4. Click OK to save the preferences.

The Arduino IDE will then point to any existing libraries in the libraries folder and run sketches under the examples folder or the src folder.

I'd restart the IDE just to be safe. Once you reload Arduino IDE, see if you are able to find the Adafruit Feather M0 board. If you can find it, you can navigate to the next steps. 

Run the following simple sketch below to ensure that you are able to upload to the Feather M0 Adalogger or to your Arduino of choice:
```
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin 13 as an output.
  pinMode(13, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(13, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);              // wait for a second
  digitalWrite(13, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);              // wait for a second
}
```

I recommend running some of the sketches found in the examples folder as well just to ensure that you have installed the above libraries correctly.

## Next Steps

Not all processes are perfect. Hence, I recommend further debugging your local repository further to ensure that you are able to analyze any of the sketches in the repository. For instance, analyze the flow_test.ino sketch under the src folder to ensure that it is able to compile the required classes in the FEMTA_Systems folder (the main source for all aspects of the FEMTA systems, from data collection to valve control via GPIOs).

## Resources
This tutorial has been written mostly with the [Adafruit resource](https://learn.adafruit.com/adafruit-feather-m0-basic-proto/using-with-arduino-ide) for the Feather M0. You can use this to assist with the installation process.