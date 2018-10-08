# Welcome to the liftAlgorithm wiki!

# Background
This page provides some background to this problem and the motivations for the project.

The project was bourne of out personal musings where I was thiking how does the lift algorthim work in a building. There can be one or more lifts (normally more than one), the lifts move around, and also users are bale to call lifts, on entering the lift they can choose the floor, lifts tend to go in one direction when assigned (they do not double back). The problem is an inherently multi threaded problem, as the parts are all moving around independently.

Further, the solution needs to be extensible to allow real life situations - lifts to be added to a building (really being taken in and ou of service), executive override, N lifts, M floors. Thus the business rules for these choices are in the liftChooser element - its role is to choose which lift to send.

# Solution Overview
The packge includes detailed java documentation to allow for changes and extensibility.


# Visual Screens
* There are also some visualiser screens to aid
* A user monitoring the system.
* Testing - allows a tester to see the various fleers being visited, lifts moving up or down, and the state of the various queue algorithms.

Visual Screens are provided for
* The lift
* * The number of the lift 
* * currentFloor
* * movingdirection = 0; // -1 down enroute, 0 stopped, 1 up enroute, -2 down positioning (ie no users), 2 up positioning no users
* * queuedFloors
* * positionFloor;

Specific Functions Added In
* Logging Framework
* Synchronisation and Multi threading
* Internationalisation

# Future Work
* The lift select buttons are envisaged to be up or down here. In some buildings we have the ability to select which specific floor we want to go to on (typically on the wall).
* More testing tools.
* A logging framework for the various events - this is being added currently.
* Internationalisation - not strictly necessary but some dates and monetary currency will be added as well.