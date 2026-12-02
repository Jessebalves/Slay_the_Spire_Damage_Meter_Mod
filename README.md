# Slay the Spire 2 Damage Meter
<details>
<summary>Table of Contents</summary>
  
- [Summary](#summary)
- [Features](#features)
- [Visuals](#visuals)
- [Technologies](#technologies)
- [What I Learned](#what-i-learned)
- [Setup and Installation](#setup-and-installation)
- [Usage](#usage)
- [Code Examples](#code-examples)
- [How to Contribute](#how-to-contribute)
- [Contact](#contact)
- [Acknowledgments](#acknowledgments)

</details>

## Summary
*Mod of Slay the Spire 2 that keeps track of players damage dealt per turn, average damage per turn, total damage over the run, and damage taken over the run. Intended to use for multiplayer :).*

## Features
<!--List the standout features of your project and what makes it unique.-->
- **Damage Dealt per Combat Tracked**: Able to see damage amount dealt by the player/players for each individual combat.
- **Damage Taken per Combat Tracked**: Able to track damage taken by each player per combat. This also keeps track of Ironclad self damage.
- **Damage Dealt over Time:** Tracks all damage dealt by each player over the entire run.
- **Damage Taken over Time:** Tracks all incoming damage from enemies, self inflicting damage, and damage from events over the entire run.
- **Cards Played Displayed:** Hovering over players name in damage meter displays cards that were played that turn. 

## Visuals
<!--*Insert images or gifs showing your project in action. Consider before/after shots, workflows, or demos.*-->


## Technologies
<!--Detail the technologies, languages, frameworks, and tools used in the project.-->
- C#
- .Net SDK
- GoDot

## What I Learned
<!-- Highlight specific skills or concepts you learned or improved upon while working on this project. This section should directly address potential employer interests. -->
- **Concept 1**: Description.

## Setup and Installation
<!--*Provide a clear, step-by-step guide to set up the project locally.*-->

Steps (Mac OS): 
1. Navigate to ~/Library/Application\ Support/steam/steamapps/common/Slay\ the\ Spire\ 2/SlayTheSpire2.app/Contents/Resources/data_sts2_macos_arm64/sts2.dll.
2. The asset pack is at ~/Library/Application Support/Steam/steamapps/common/Slay the Spire 2/SlayTheSpire2.app/Contents/Resources/Slay the Spire 2.pck.
3. Make copies of 0Harmony.dll and sts2.dll to a different directory. This is to prevent interference with and overwriting the original files.

Steps (Windows): 
1. Navigate to C:\Program Files (x86)\Steam\steamapps\common\Slay the Spire 2\data_sts2_windows_x86_64 to locate the 0Harmondy.dll and sts2.dll files.

## Usage
*This project has limited usage due to restricted API keys and security behind our own database. Users can connect their own database through the python file running flask.*

## Code Examples
<!-- *Show small, but significant snippets of code from your project.* -->
<img width="598" height="812" alt="Screenshot 2026-08-07 131721" src="https://github.com/user-attachments/assets/360b9c12-0eaf-4b01-9e45-fbe4ffc56df0" />


## How to Contribute
<!--*Encourage contributions and provide guidelines for how others can help.*-->
Our system uses Flask on the backend. The easiest way to help is to add your town: write its rules in `towns/<town>.json` and its street list in `data/<town>.csv`, as described in [towns/README.md](towns/README.md). A new pickup type, such as grass and leaves, is one more entry in the town's file and shows up as its own row in the table.

## Contact
<!--- *First and last name* - *Email address*-->
- *Jesse Alves* - *jessebalves@gmail.com*
- *Daniel Lordelo* - *daniellordelo@gmail.com*
<!--- *Any other contact information*-->

## Acknowledgments
<!--*Credits to individuals or resources that helped you during the project.*-->
- Mega Crit
- The Architect
- https://github.com/jiegec/STS2FirstMod/tree/master 
