Links to all the architecture and design artifacts. Initial design and iterations on the designs should be 

present

Game1：Use ‘xml’ and ‘Activity’ basic framework.Through click event to judge the current game state for the 

game to start or over.

Game2：Use ‘Surfaceview’ framework. Through the Switch (state) to judge the current state game for the game to 

begin, or game, or game over. Add a thread, every run, refresh once the draw () to draw the current view, refresh 

a logic () changed monster current location and animation frames. Through the canvas of the implement interface 

jump, refresh the current state of the protagonist and the monster. When a collision occurs in character and 

monsters, the game ends, can choose to try again or press return key to return to the interface of the game.


架构：
GameWelcomeActivity.java-------游戏欢迎界面

MenuActivity.java -------------游戏菜单界面

HelpActivity.java--------------游戏帮助界面

Game1Activity.java-------------游戏一界面

Game1_First_Descrip.java-------游戏一介绍界面

Game1_Second_Descrip.java------游戏一进入游戏二的说明

RankingActivity.java-----------游戏一排行榜界面

Game2Activity.java-------------游戏二界面

PLAYER.java--------------------游戏二的主角

enemy.java---------------------游戏二的敌人

gameoverfront.java-------------游戏二结束时的进场动画效果。

gameover.java------------------游戏二结束界面

[架构图](http://pan.baidu.com/s/1hqpV9Xy)
