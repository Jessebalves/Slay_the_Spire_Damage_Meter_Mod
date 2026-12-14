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
- **Decompiling**: How to use the .NET SDK and ilspycmd to decompile .NET C# assemblies.

## Setup and Installation
<!--*Provide a clear, step-by-step guide to set up the project locally.*-->

### Steps (Mac OS): 
1. Navigate to ~/Library/Application\ Support/steam/steamapps/common/Slay\ the\ Spire\ 2/SlayTheSpire2.app/Contents/Resources/data_sts2_macos_arm64/sts2.dll.
2. The asset pack is at ~/Library/Application Support/Steam/steamapps/common/Slay the Spire 2/SlayTheSpire2.app/Contents/Resources/Slay the Spire 2.pck.
3. Make copies of 0Harmony.dll and sts2.dll to a different directory. This is to prevent interference with and overwriting the original files.
4. Download the .NET Software Development Kit (.NET SDK) at https://dotnet.microsoft.com/en-us/download
5. After the .NET SDK is installed, run the command `dotnet tool install -g ilspycmd`

### Steps (Windows): 
1. Navigate to C:\Program Files (x86)\Steam\steamapps\common\Slay the Spire 2\data_sts2_windows_x86_64 to locate the 0Harmondy.dll and sts2.dll files.
2. Make copies of 0Harmony.dll and sts2.dll to a different directory. This is to prevent interference with and overwriting the original files.
3. Download the .NET Software Development Kit (.NET SDK) at https://dotnet.microsoft.com/en-us/download
4. After the .NET SDK is installed, run the command `dotnet tool install -g ilspycmd`

## Usage
*If you would like to use this mod for yourself, follow the instructions in the Setup and Installation section for your corresponding operating system.*

## Code Examples
<!-- *Show small, but significant snippets of code from your project.* -->


## How to Contribute
<!--*Encourage contributions and provide guidelines for how others can help.*-->


## Contact
<!--- *First and last name* - *Email address*-->
- *Jesse Alves* - *jessebalves@gmail.com*
<!--- *Any other contact information*-->

## Acknowledgments
<!--*Credits to individuals or resources that helped you during the project.*-->
- Mega Crit
- The Architect
- https://github.com/jiegec/STS2FirstMod/tree/master 
