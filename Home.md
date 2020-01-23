Welcome to the _OPP4_ wiki!

# itroudction
the main purpose of the project is 
create directed weighted graph with robots and fruits such that the purpose of the robots is to eat as much fruit as possible untill the game end.
there is some classes that relize the graph:
# gameClient

## Fruit
* in Fruit class we get from the server all the fruits that Belong to the game that the user choose, and place them on the graph.
we have two type of fruits:banana and apple.(the type of the banana is -1 and the type of the apple is 1). 

## KML_Logger
in KML_Logger class we create kml file that show on google earth the path that the robot Passed during the game. 
in the end of the game the user have option to open this kml file and see all the paths of all the robots during the game.
##  MyGameGUI
in this class we Represent the graph to the screen with all the robots and fruit. in addition, all the changes of the movment of the robots and frutis relized in this class.

## MyGameGui_Manual
in this class we Represent the graph to the screen with all the robots and fruit.
the user need to click on the robot and the Vertex he want the robot will go, for place the robot in manual way. 

## Robot_Algo
in Robot_Algo class we get from the server all the robots that Belong to the game that the user choose, and place them on the graph. int the bigging we place each robot near fruit So it has a good starting position. in the automatic verison, all of the robots move all the time to the fruit that close to them and eat as much as possible fruits untill the game end.

## StdDrow_GUI
with the help of this class we draw the graph. we creat all the sizes of the window that the graph is represented
in, and create the grpah by the information that we get from the server. in this class we update all the time the graph when the robots move or when robot eat a fruit.  


<img width="539" alt="T" src="https://user-images.githubusercontent.com/57071074/72688274-153b2500-3b0e-11ea-89c6-584a89ea11e0.png">

<img width="565" alt="pic" src="https://user-images.githubusercontent.com/57071074/72737163-b75b1b80-3ba7-11ea-936d-ae423ec3f89c.png">

<img width="686" alt="google_earth" src="https://user-images.githubusercontent.com/57071074/72726224-7acff580-3b90-11ea-944a-3523f6edd835.png">


## extend the project
in this extend we can to read details and insert details into database. in every game we connect to the server, and after we finish the game, we upload to the server some details: the rank of the robot,how much games we played,our best grade of the current game, and our current stage.(the stages are the number of games, and we can to step up in stages only if we passed the Previous steps in specific grade.-See the table in the image below).
After a game we play, we upload to the data base all this details. As part of our project we there is another students in our class that do the same project and upload to the server their results. That way we can compare our results with other people and see which robot was able to eat more fruit in the time frame for each game. 
![WhatsApp Image 2020-01-23 at 00 32 08 (1)](https://user-images.githubusercontent.com/57071074/72940885-63536100-3d78-11ea-840d-9fcff4ae408f.jpeg)

*here you can see how we read from the database all details you need
<img width="539" alt="db1" src="https://user-images.githubusercontent.com/57071074/72941944-ed042e00-3d7a-11ea-9ada-2d9515f572b1.png">



