## Welcome to the Home-Station wiki!


## App name:  棱不棱
## Team   棱不棱开发团队

# Team members
黄旭能
王兼信
郭乔炜

ProductOwner: 黄旭能 郭乔炜  ScrumMaster：王兼信 

# Short description of the app

   "Can You", this game is a contest by clicking fingers game speed and reflexes. It is divided into two small 

game, the first game is through clicks to compete within a specified time the speed of the fingers. The second 

game is by controlling the protagonist from monster, a reaction rate to see fingers.


## Idea Proposal
[Idea Proposal](https://github.com/can-you/Can-You/wiki/Idea-Proposal) 
•
## Product Backlog
[product  backlog](https://github.com/can-you/Can-You/wiki/product-backlog)


## software development inflection
[software development inflecton]( ) 



##架构文档

[jiagou file]( https://github.com/can-you/Can-You/wiki/Architecture-&Design )




Architecture &Design

Links to all the architecture and design artifacts. Initial design and iterations on the designs should be 

present

Game1：Use ‘xml’ and ‘Activity’ basic framework.Through click event to judge the current game state for the 

game to start or over.

Game2：Use ‘Surfaceview’ framework. Through the Switch (state) to judge the current state game for the game to 

begin, or game, or game over. Add a thread, every run, refresh once the draw () to draw the current view, refresh 

a logic () changed monster current location and animation frames. Through the canvas of the implement interface 

jump, refresh the current state of the protagonist and the monster. When a collision occurs in character and 

monsters, the game ends, can choose to try again or press return key to return to the interface of the game.


## Content



• Link to the content (questionnaire, pictures, links etc…) • This may be in GitHub issues and labelled as Content • We need to have access to all the content in one click!


## Scrums



• Organized in inverse chronological order with the names of the developer who submitted the scrum and the date it was submitted • Sprint 1 • Spring 2 • Sprint 3


## Sprint Planning
[scrum planning1](https://github.com/can-you/Can-You/wiki/Sprint1Planning1) 
[scrum planning2](https://github.com/can-you/Can-You/wiki/Sprint1Planning2) 
[scrum planning3](https://github.com/can-you/Can-You/wiki/Sprint1Planning3) 


Demo & Retrospectives

Organized in inverse chronological order 

Demo & Retrospectives 3

Demo & Retrospectives 2

Demo & Retrospectives 1

Demo3，whole assembled into a recruit games, activity 1 to join Animation Animation and folder list function, 

2 new activities, mainly on the canvas to write from games.
    
Demo2，In the process, added the countdown function. Implements the click screen for a value within a certain 

time, to carry on the optimization of the interface, the whole game theme design for clicking the cornucopia 

(button) off the style of gold coins
   
 Demo1，for obtaining the clicks and display screen is an implementation of APP, interface design, implementation 

to click on the button on the text on the rise.


## Scrum meetings
[scrum meeting1](https://github.com/can-you/Can-You/wiki/Scrum-meeting1) 
[scrum meeting2](https://github.com/can-you/Can-You/wiki/Scrum-meeting2) 
[scrum meeting3](https://github.com/can-you/Can-You/wiki/Scrum-meeting3) 
[scrum meeting4](https://github.com/can-you/Can-You/wiki/Scrum-meeting4) 
[scrum meeting5](https://github.com/can-you/Can-You/wiki/Scrum-meeting5) 
[scrum meeting6](https://github.com/can-you/Can-You/wiki/Scrum-meeting6) 
[scrum meeting7](https://github.com/can-you/Can-You/wiki/Scrum-meeting7) 
[scrum meeting8](https://github.com/can-you/Can-You/wiki/Scrum-meeting8) 


## Tasks




 Assign each task to a team member向团队成员分配每项任务



 Estimate the amount of time for each task每个任务的时间估计量




 Plan for work minimum 计划工作时间


Testing

Link to bug reports organized by sprint

oSprint 1    https://github.com/can-you/Can-You/wiki/SprintPlanning1Test

oSprint 2    https://github.com/can-you/Can-You/wiki/SprintPlanning2Test

oSprint 3    https://github.com/can-you/Can-You/wiki/SprintPlanning3Test

Reports on testing

 Game1：

(1)Because the activity jumping is so slowly that the background music can not adjust completely.

(2)Because using the basic component of android,the UI of the game is not friendly enough and there is a bug on 

 the ImageButton that if you touch where is not in the place of button,it will response as you touch it.

Game2：

（1）the difficulty of simple and difficult to control has deviation.		    

（2）Because the game protagonist is too big, can play less.
       
（3）The game process, the background music cannot adjust.

（4）Collision function processes improper, cause the player haven't met just died.

             
##Process description

Reflection on the process used during the project (to be done at the end of the semester)

(1) the racing game life cycle is too short, in order to make the game more resistant to play, we need to
 
add a variety of styles of checkpoints, make it through security checkpoints, to make the game longer life span.

(2) the design should give special attention to the game's interface, need combined with artistic 

aesthetic feeling, good color combination of changes in temperature, the layout of the set position, coordination

 of feeling better attract more players.

(3) page setup jump more fully consider the player point of view, such as attention to write the game 

tips statement, placing a simple button tips, etc

##Communications

Description of all the team communication (chats, face-to-face meetings, SMS, social networks…) 

Our team communicate by face-to-face meetings,QQ,Weixin and social networks.



## Calendar



• Link

##Tools

List of tools for the project organized by Project Management, Technical and Communications tools

List all the tools

Tools:Eclipse,AVD(android virtual machine).


## NB:



• The organization of the wiki is important • The English is important • The form is important. It must be easy for the reader to go through all the material • Create pages if necessary to make the documentation easier to read • Please do not use long urls. Use short urls • The organization of the wiki can be changed but all the components must be available • The size of the images on the wiki must be adapted



Status
 API
 Training
 Shop
 Blog
 About
 Pricing
 