# Starfleet mine clearing exercise evaluator
## Run the programs

First, open the Windows command line or a terminal.
### Compile

Inside the source folder of /src, run

`javac Evaluator.java`

it will compile all related .java files.
### Run
There are two ways to run the evaluator: 
* Using class files: in the folder where all classes are located (for example, the /src folder), run 

`java Evaluator 'field_file' 'script_file'`

* Using the jar file: in the folder where the Evaluator.jar is located, run

`java -jar Evaluator.jar field.txt script.txt`

field_file is the name of the file that contains the field; script_file is the name of the file that contains the steps.

### Examples of runs
See the screenshot below for two example runs of the evaluator.

![Two example runs](https://github.com/jx5c/mine-clearing-evaluator/blob/master/exampleRun.jpg)


## Quick Summary
This section briefly reviews the key design choices I made in the implementation.  

### Coordinate system
* The coordinate system is set differently from the way described in the exercise specification. In the specification, the y-axis is pointing south. Basically, visually going "north" means the y-coordinate will decrease. My implementation of the coordinate system is different. The y-axis is pointing north. The y-coordinate increases when the ship goes north. The x-coordinate increases when the ship goes east. The coordinate system is set in this way so that the meanings of the moves, (i.e, north, south, east, and west) are consistent with the specification. For example, move "north" will increment y-coordinate of the ship. Also, such implementation is more similar to traditional coordinate systems. 
* The coordinate system is created when the field file is loaded. Every mine is setup with its x-coordinate and y-coordinate when the field file is loaded. The first character of the field file is at position (0, 0). The x-coordinate increases when more characters in the same line are read. The y-coordinate decreases when new lines are read. The example used in the exercise specification is as below. In my code, When this field file is read, the top-left corner of the grid is coordinate (0, 0, 0), the ship is at (1, -1, 0), and there are three mines at (2, -1, -1), (1, 0, -5), and (0, -2, -27). They are different from the coordinates in the specification. 

![](https://github.com/jx5c/mine-clearing-evaluator/blob/master/example.jpg)

### Tracking all mines
Two data structures are used to track the mines. 
* The first is a HashMap that saves the mappings from 2D location (x,y) to the mines. The keys of this HashMap are string representations of (x,y). The values of the HashMap are the mines. If the ship fires, remove the entries in the HashMap accordingly. 
* The second is a PriorityQueue that saves all the mines. The purpose of this PriorityQueue is to store the mines and rank them by their z-coordinates. The first element of the queue is the highest mine. Whenever the ship passes the first element of the queue, the script fails. Using this PriorityQueue can reduce the performance overhead for searching the highest mine. 

### Printing the mine field
When printing the grid, the vessel needs to be the center of the grid and the grid should be no larger than necessary. To accomplish this, I calculate the maximum distances on x-axis and y-axis between the vessel and all mines. The two max distances are used to locate all x- and y-coordinates needed. A double Loop is used to go through all coordinates within the distances and print a mine if the coordinates exist in the HashMap. 

### Calculate the score
Total numbers of fires and moves are recorded constantly. If the script passes, a function is called to calculate the final score. 

### Horizontal speed and vertical speed
In the specification, the vessel is moving and dropping with 1Km/s. The design of my code can be easily extended to support different rates. 

## Design
Five classes are created for the exercise: 
* Evaluator. This class contains the main function to run the programs. It contains several important functions:
  * LoadField(String fileName). This function loads the field and mines into an instance of the class MineField. Exceptions are thrown when the file is incorrectly formatted. 
  * LoadScript(String fileName). It loads the script files into an ArrayList of steps. 
  * runEvaluation(). It loops through all the steps and calls the functions in MineField accordingly. The function follows the requirements of the output. 
  * computeScore(). It computes the score for a script if it passes and ends. 
* MineField. This class represents the mine field. As mentioned above, it has a priorityQueue and a HashMap to track all mines. It has an instance of the vessel. Some of the major functions include:
  * fire(String instruction). It removes the corresponding mines recorded in the HashMap and PriorityQueue. 
  * Move(String direction). It changes the coordinates of the vessel. 
  * PrintField(). It prints the current mind field. First, it calculates the necessary ranges of the grid. And then it loops through all the mines to find the right character for each mine.  
  * passMine(). It checks if the vessel passed a mine. It compares the z-coordinate of the vessel with the top element of the PriorityQueue. 
* Position. This class represents the position in the cuboid. It has three attributes, x, y, and z. One important function is:
  * mk2DPositionStr(int x, int y). It returns a string for (x,y) and the string is used as the key in the HashMap for tracking mines. 
* Vessel. This class extends the Position class. It can be extended to support more attributes. For example, the speed of the vessel can be changed into different values. 
* Mine. This class extends the Position class. It can be extended to support more attributes as well. 