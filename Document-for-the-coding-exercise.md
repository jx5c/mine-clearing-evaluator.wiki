# Starfleet mine clearing exercise evaluator
## Quick Summary
Several key points:

* The coordinate system is set differently from the way described in the exercise specification. The y-coordinate increases when the ship goes north. The x-coordinate increases when the ship goes east. 
* The coordinate system is created when the field file is loaded. Every mine is setup with its x-coordinate and y-coordinate when the field file is loaded. The first character of the field file is at position (0, 0). Then, the x-coordinate increases when more characters are read. The y-coordinate decreases when new lines are read. The example used in the exercise specification is:

![](https://github.com/jx5c/mine-clearing-evaluator/blob/master/example.jpg)

represents a cuboid of 3*3*27. When this field file is read, the top-left corner of the grid is coordinate (0, 0, 0), the ship is at (1, -1, 0), and there are three mines at (2, -1, -1), (1, 0, -5), and (0, -2, -27).

* Using a HashMap to save mappings from 2D location (x,y) to the mines;



###Example
* Item 1
* Item 2
  * Sub Item 1
  * Sub Item 2

Summary: 
(1) Using stack to recursively evaluate cell values; 
(2) If the cell to be evaluated exists in the set which contains all cells being evaluated, cyclic dependency exists
(3) support negative numbers


Run:
javac Spreadsheet.java
java Spreadsheet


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
