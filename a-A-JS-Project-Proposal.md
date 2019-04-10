# JS PROJECT PROPOSAL

## Background

In late 2018, I began writing a JS musical step sequencer called Groove Pizzeria. Groove Pizzeria is based off my academic colleague, Ethan Hein’s, circular step sequencer, Groove Pizza, which functions as both an instrument and a rhythm visualizer. Groove Pizzeria differentiates itself from its predecessor by visualizing the musical concepts polyrhythm and polymeter. Groove Pizzeria is currently in the working prototype stage. 

## Functionality and MVP

For this project, I would like to bring it a bit further down the road by:
 	1.	making its design responsive, 
	2. 	adapting its audio features to work across browsers,
	3. 	creating an interactive tutorial, 
	4.	and introducing an ability to add additional step sequencing interfaces, or pizzas.

## Design 

Below is an image of Groove Pizzeria in its current state. My new version will include tutorial modals that will succinctly guide a user through my app, however, it is equally possible to drag and drop and immediately interact with the interface. 

[[https://github.com/tylerbisson/Grooove-Pizzaria/blob/gh-pages/prototype%202.jpg]]

## Architecture and Technologies 

This project uses the following technologies: 
	
- JS for logic 
- the web audio API for sound 
- p5.js for visualization

The file structure for Groove Pizzeria will be separated a file that handles the logic for each sequencer interface, a file to render on the canvas, a file to handle the tutorial modals, and a file to handle audio assets. 

## Implementation Timeline 

Day 1: 
	- refactor code to achieve responsive web design
	- allow program to resolve audio handling differences between browsers
Day 2: 
	-  create modals that can be placed over GUI
	-  create system that deploys tutorial modals in order 
Day 3: 
	- same as day 2 
Day 4: 
	- make creation of sequencing interfaces modular 
	- make control for user to add sequencing interfaces
Day 5: 
	- same as day 4 
