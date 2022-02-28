## PBL Plan
Goal was to implement these different types of code into our technicals to ensure they blend into our website, but are still able to be shown for the Create Task. There are 4 different written types of code: Data Abstraction, Managing Complexity, Procedural Abstraction, and Algorithm Implementation.  

StudyOwl is a studying website that encourages students to learn in a more efficient manner. One of the main features of the studyowl is the StudyRoom where students are inserted into the right environment to concentrate. While there are many features to help students focus, the studyowl team believes that hard word should be balanced with small breaks to give the brain time to reset. This learning strategy will be implemented in a BreakRoom which directly compliments our StudyRoom. Inside the break room will be mind stimulating games so that students can improve their logic and reasoning skills even while not studying. These games will be part of the create task project and include word games, memory games, etc.

## Ideas
Complex interactive quiz game called "Which BLACKPINK Member Are You?" that can be implemented into the Break Time portion of our website and contains multiple features which expresses creativity. There is a total of 4 questions that contains 4 different options. A numerical value (1, 2, 3 or 4) will be assigned to each of the options, and different ranges of ending point values will correspond to different BLACKPINK members.

Feature ideas: random BLACKPINK fact generator, display BLACKPINK's top YouTube mvs, changeable backgrounds using buttons <br> 

[Link to Quiz](http://127.0.0.1:5000/quiz1/) <br>
[Link to Video](https://drive.google.com/file/d/1Xfp15B5-ZlGGc_erR21kA9IIkjmJ2DQT/view)

## Requirements
| Requirements       |  Implementation |
| :----:     |     :----:     |
| Program Purpose and Function|  Input will come from user clicking his/her choice under the questions. Program output will return based on which member's number range did the total score of user fells within.     |
|  Data Abstraction  |  A list of facts in random BLACKPINK fact generator. A random math function will generate an index for this list to select a random fact and display it on the page.   |
| Managing Complexity   | The code will be strictly organized. All javascript functions will be in a specific .js file and the code within will be organized and called multiple times. Instead of the facts being stored in individual variables, they are stored in a single list. Without this list the code will be unorganized and the list allows the fact to be called easier. The list containing the word that the user guessed will be called in multiple places to see if any of the letters match any of the corresponding letters in the real word list.   |
|  Procedural Abstraction  |  Functions in js file will be called multiple times in different places. For example, a function to display facts and change background will be in a seperate js file and be called in the html file using functionName().   |
| Algorithm Implementation|  There will be an algorithm that tallies up the users’ answers to the quiz and determines which member their personality is the most like. A numerical value will be assigned to each of the options, and different ranges of ending point values will correspond to different BLACKPINK members.    |


## Code Commits
* [BLACKPINK Quiz html, js, css files(including features: random fact generator, mv display, different background buttons)](https://github.com/samayass/flask_portfolio/commit/8a6449dc3bf1ef47e4489c412af7e0ff20a4b2cd) <br>
* [Add BLACKPINK Quiz to main and navbar](https://github.com/samayass/flask_portfolio/commit/0ae3c1b1d01c6cd3a52a01338614db67488c07f6)

