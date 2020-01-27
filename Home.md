Welcome to the oopTask4 wiki!

# Data_Structure package
we used the API from the previous task,with an additional constructor:

##  public DGraph(String file_name) 
constructs DGraph from a Json format file using the known JSON ang GSON libraries.

# fruit
i created this class so we can save of type objects Fruit from the game-server so i can use it more easily.
the fruit object of the server can be invoked only by Json string. i used the 
<private Point3D pos>
< private double value>
< private edge currEdge>
< private int type> 
members for this one.


# robot
i created this class so we can save of type objects Robot from the game-server so i can use it more easily.
the RobotG object of the server can be invoked only by Json string. i used the 
< public static final double _STARTINGPOINTS_ = 0.0D>
    <public static final double _DEFAULT_SPEED_ = 1.0D>
    <private graph currGraph>
   <private int id>
    <private Point3D position>
    <private double speed>
    <private int currNodeDest>
    <private int currNode>
    <private double points>

# dijkstra,Vertex and minHeap classes

this classes i added after the need of improve my auto-mat game-play. i used a very large time-consuming algorithm in my previous task,and i found it very difficult to pass the server levels. i improve the algorithm by using dijkstra algorithm with implantation with minHeap as shown in class. now,every time i calculate the shortest path from a robot to a random fruit, i do it in O((M+N)*LOGN) where M is the number of nodes in the DGraph, and N is the number of elements in my current minHeap.

# algorithms Package

you can find here the good and old graph_algorithm class that i used in my previous tasks, with variety of algorithm i can perform on class(as the useful shortestPath and shortestPathDist, being used all the time as part of my automation gameplay)

# gameClient Package

i found it more apropriate to move the UI, Automatation and Kml_Logger classes to a new package called gameClient.

# automatation

this class enable the automate gameplay

##  public automatation(int l,String kmlPath)
constructor creating new MyGameGui(explained below) and getting the data kmlPath and level number for further Kml converting use.

public void startGame(int l)
creating singleRobotThread(explained below) for every robot in the robot list. in the end creating a kml format file on the name of the game level and saving all the game data on it.

made a couple changes in the automation class. for thread synchronization  issue, i moved the process of choosing a fruit and moving to that fruit for each robot from singleRobotThread to this class, as well create new member to this class called eatenFruit thats represent a list of fruit that's been choosed by a robot and a robot is on the way to eat them, so another robot wont chose this fruit.

the functions below:

##  synchronized public List<Data_Structure.node_data> chooseFruit(graph_algorithms ga, robot r, MyGameGui mg)

this function is synchronized,means that because of every robot moving by his own running thread, every robot can enter each time to the function and chose fruit, preventing other robot to chose the same fruit and waste time.while the game is running,and the checked fruit is not in eatenFruit list meaning he is not been choosed yet, calculate what is the shortest path for the nearest fruit to each robot,using the ShortestPathDist algorithm from the previous task, saves the way(and the variable name that's saving that is actually called @way by using shortestPath and sending that to the robot thread.


## public void moveRobots(List<Data_Structure.node_data> way, robot r, MyGameGui mg)
 
that thread is not synchronized, letting the robot move together.the thread is getting a way variable, a list of all the nodes the robots i supposed to walk to take the fruit and moving the robot in this that direction. theres a possibility the robot is moved to the given location and yet didn't picked the fruit(because of MOVE THREAD issue) if so, i removed the fruit from eatenFruit list so this fruit will be given the lucky chance to get eaten.

i also added the option to sent the current game kml format file to the servet using sendKML(MY KML FILE) command after the game is finished.

****NOTICE** IF YOU WANT TO TEST THE AUTOMATE GAMEPLAY,YOU NEED TO CREATE AUTOMATATION OBJECT WITH THE REQUESTED PATH WHERE YOU WANT TO CREATE THE KML FILE AND THE LEVEL NUMBER,THE PLAYER ID THAT YOU WANT TO LOG ON THE SERVER WITH,TO CREATE A LIST OF MAXIMUM MOVES IN EACH CASES TO CHECK YOUR SITUATION ON THE SERVER GAMES AND USE THE SETLEVELMAXMOVES TO DEFINE THAT,AND THEN CALL THE FUNCTION STARTGAME FROM THE OBJECT,WITH THE LEVEL NUMBER.**

# KML_Logger

this class creating kml file

## public KML_Logger(gui_Object go)
constructor getting data to a MyGameGui object

## public void writeKml(int level,String path_Name,String placeMarks)
creates a kml format on the path on the name of the level.this function receive the Placemark string containing all the Placemarks.

## public String addPlaceMark(String type, Point3D objectLocation)
creating a Placemark with the object location and type.  

# UI

this class enable the user gameplay.

## public UI(int l) 
constructor creating a new MyGameGui with the requested level <l> and drawing the UI board.

## public void startGame() 
starting the game using initGame of MyGameGui(explaind below) function and printing the result at the end.

**NOTICE IF YOU WANT TO TEST THE CLASS YOU NEED TO CREATE UI OBJECT WITH THE REQUESTED LEVEL,AND PLAYER ID THAT YOU WANT TO SIGN TO THE SERVER WITH,AND THEN USE START GAME FUNCTION OF THIS OBJECT!!**

# GUI Package

# gui_Object

this class help as saves the game server data more easily and NOT in json format so we can access the data more easily

## public gui_Object(ArrayList<fruit> f, ArrayList<robot> r, Game_Server g,DGraph g2)
constructor that save the fruit list,robot list, the game data itseld and the game graph to my guiObject.

# MyGameGui

my main class of this task the the Gui manager.

## public MyGameGui(int s) 

constructor that initial Jframe and kml logger object with an guiObjcect  that i created using SingleGameCreator(explained below) static function create().

 ## public void initGame()

start the game using startGame function of the game server, activating the clock using activateClock() (explained below) function and creating drawing thread and moving thread(all threads explained below!).

## public void printReasult() 
printing the result by adding all the robots points at the end of the game.

## public void initGui() 
scaling the graph objects so we can show the object more clearly using scale() function. drawing the board.

##  private void activateClock()
creating new clock thread.

##  public void drawPanel()
creating a ui panel on our Jframe member with buttons so the user can move the robots. i used Action Listeners.

##  public void drawBoard()
drawing the board with the nodes and edges using the previous task algorithm(based on stdDraw library).in the end calling the drawFruitsAndRobot() function.

##  public void drawFruitsAndRobots() 

calling the drawFruits() method and calling the drawRobot() method for each robot. before calling the drawRobot() method saving the robot unscaled location and data by kml format on our kml.placeMarkList member for further use using addPlaceMark() functions from KmlLogger class.

## private void drawFruits() 

saving the fruits unscaled location and data by kml format on our kml.placeMarkList member for further use using addPlaceMark() functions from KmlLogger class. then scaling the fruits location and printing them by type(coin for fruit on positive shape edge and cherry for fruit on unpositive shape edge).

## static double scale(double data, double r_min, double r_max, double t_min, double t_max)
scaling a location .

i added in this task the important : 

##  public void printFromDB() 

function. in this function i read data from the server DB. i read my data and printing it with JDialougBox. the data that is printed is how much games i played, in each level what is my best achivment, and what is my position in equivalent to the all the players played the game in this server.

**NOTICE YOU NEED TO SET THE ICONS OF THE OBJECT PATH USING SETPATHS METHOD.IN TEST PARTICULARLY.**

# SingleGameCreator

as its name,creating a single game.

##  public static gui_Object create(int level)
creating a gui object using the data from the game server with the requested level.

## public static ArrayList<fruit> findingCurEdge(Game_Server game) 
finding the current edge of each fruit so we can determine the fruit location for the gui. i used distance formula and created a function for that(if the fruit distance from each node of the add is equal to the distance of the nodes of the edge with EPSILON range,the fruit is located on this edge).as i wrote on the Issue tab, i was unable to find the current edge for all the fruits and for the fruit i didnt find location i put them on a default edge.

##  private static double distanceFormula(Point3D p1, Point3D p2)
simply calculate the distance from p1 to p2 using the mathematical formula.

# Threads

## clockThread

while the game is running, show the how much time is left to play the game using jframe label box.

## drawingThread

while the game is running, draw the board(graph,nodes and edges) so we can get the updated location of all the object all the time.

## movingThread

while the game is running, use the game server function move() every 100 millisecond, so the robots will move all the time.i show the movement of the robot using the drawingThread.

## SingleRobotMovingThread

this thread is activated only in automation version of the game. moving each robot.

**I ADDED MY GUI AND KML LOGGER JUNIT TEST CLASS FOR YOUR USE IF YOU WANT.i ADDED THE 1-24 LEVEL KML FILES UNDER DATA FOLDER*