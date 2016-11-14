# Starfleet mine clearing exercise evaluator
## Quick Summary
Several key points:

### Coordinate system
* The coordinate system is set differently from the way described in the exercise specification. The y-coordinate increases when the ship goes north. The x-coordinate increases when the ship goes east. The coordinate system is setup in this way so that the meanings of the moves, (i.e, north, south, east, and west) are consistent with the specification. For example, move "north" will increment y-coordinate of the ship. 
* The coordinate system is created when the field file is loaded. Every mine is setup with its x-coordinate and y-coordinate when the field file is loaded. The first character of the field file is at position (0, 0). The x-coordinate increases when more characters in the same line are read. The y-coordinate decreases when new lines are read. The example used in the exercise specification is as below. In my code, When this field file is read, the top-left corner of the grid is coordinate (0, 0, 0), the ship is at (1, -1, 0), and there are three mines at (2, -1, -1), (1, 0, -5), and (0, -2, -27). They are different from the coordinates in the specification. 

![](https://github.com/jx5c/mine-clearing-evaluator/blob/master/example.jpg)

### Tracking all mines
Two data structures are used to track the mines. 
* The first is a HashMap that saves the mappings from 2D location (x,y) to the mines. The keys of this HashMap are string representations of (x,y). The values of the HashMap are the mines. If the ship fires, remove the entries in the HashMap accordingly. 
* The second is a PriorityQueue that saves all the mines. The purpose of this PriorityQueue is to store the mines that are ranked by their z-coordinates. The first element of the queue is the highest mine. Whenever the ship passes the first element of the queue, it fails. Using this PriorityQueue can reduce the performance overhead for searching the highest mine when needed. 

### Printing the mine field
When printing the grid, the vessel needs to be the center of the grid and the grid should be no larger than necessary. To accomplish this, I calculate the maximum distances on x-axis and y-axis between the vessel and all mines. The two max distances are used to locate all x- and y-coordinates needed. A double Loop is used to go through all coordinates within the distances and print a mine if the coordinates exist in the HashMap. 

### Calculate the score
Total numbers of fires and moves are recorded constantly. If the script passes, a function is called to calculate the final score. 

### Horizontal speed and vertical speed
In the specification, the vessel is moving and dropping with 1Km/s. The design of my code can be easily extended to support different rates. 

## Run the programs

### Compile
javac Evaluator.java
### Run
java Evaluator 'field_file' 'script_file'


A certain amount of comments are put in the source code


## Design
Five classes are created for the exercise: 
1. Evaluator. This class contains the main function to run the programs. 
(1)	Evaluator. This class does the following:
a.	
(2) MineField. This class represents the 
(4) Position
(5) Vessel

***

***
