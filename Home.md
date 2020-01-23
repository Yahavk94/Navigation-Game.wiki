_**Hello and welcome to the Maze of Waze wiki!**_

## _Overview_

_The Maze of Waze is a simple game, in which the chosen character (Mario or Luigi) collects red or yellow mushrooms with two optional game modes : Manual and Automatic._

### _Manual mode_

_In the manual mode, first you choose where to place the chosen character._
_Depending on the level, you have to place one, two or three characters._
_After setting up the board, the time starts running automatically._
_In the top right corner, the remaining time is displayed._
_Your objective is to collect as many points as possible before the time runs out._
_To collect points, move the chosen character over the mushroom._

**_How to move the chosen character?_**

_Press the Move button, at the top of the window._
_Choose the ID of the character you would like to move (chosen ID between 0 and 2)._
_Then, choose the node you would like to move the character to._
_The chosen node has to be an adjacent node to the one the character is currently standing on._

**_Important note_**
* _Red mushrooms are located on the edge from the node with the lower ID to the node with the higher ID (for example 23 to 34)._
* _Yellow mushrooms are located on the edges directed from the higher ID node to lower ID node (for example 31 to 8)._
* _Mushrooms have different values (points you get for collecting them)._
* _Edges have length, i.e. time it takes to traverse the edge._


### _Automatic mode_

_In this mode we tried our best to automatically lead the characters on their way through the maze_
_to collect the highest possible amount of points._
_We are aware of the fact that we have not reached an optimal solution, but here is a short explanation of_
_our attempt :_
* _We placed the character(s) next to the fruits with the greatest value._
_Each character runs in its own thread, in which it calculates the "profit" for each mushroom, chooses the greatest_
_profit mushroom and then moves it towards the found mushroom on the respective shortest path._
* _How do we calculate the "profit" : The profit is the ratio of value of the mushroom to distance to the mushroom._
_The value is given and the distance is calculating by making use of the graph data structure and its algorithms_
_from previous projects._
* _After the character chooses its mushroom, it is made inaccessible to the other characters._
_This is to prevent the other character to move towards the same target._
_We know that this is not quite optimal since the same mushroom could bring a higher profit to another character,_
_but it is a step in the right direction._

### _Ideas for Improvements_

_We had a couple of ideas how we could optimise our algorithm and reach a higher point count. These are not implemented yet, because of lack of time :_

* _Instead of deleting making the mushroom "inaccesible" to the other characters, place it in a data structure, so it can still be chosen for a different character as a target, if its respective profit is higher than of the character who has previously chosen that mushroom._
* _Optimization of the "profit" function : The profit of a mushroom for a character does not include any mushrooms it might pass on its way to the target mushroom._