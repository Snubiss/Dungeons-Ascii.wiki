The Purpose:
   The goal of this application is pure enjoyment. Once the application
   loads, the main menu will display on the screen and request the number
   of user's that want to play the game. Next, the game will request all
   of the players' names. All of the players will then choose a class to
   play the game with. Once we have our names and classes the game will begin
   The game is turn based and combat will not begin until the player 1 attacks  
   player 2. Both players will have 3 abilities and 1 special move. Special moves
   are only allowed 3 times per game. Once combat is started both players will take turns 
   attacking until a player's health reaches zero. When the fight ends, the player(s) will be 
   prompted to fight again or quit. The player(s) will gain levels based on 
   opponent kills up to the max level of 30. Attaining higher levels increases the players 
   critical strike chance, hit chance, damage, strength/intel (depending on class)
   and maximum health.

   ----   NOTES  ----

   If you find yourself in need of help, feel free to pull up the help menu within
   the game by pressing 'i'.

   Custom hotkeys have been coded into the engine but the option is not currently
   available to the user to set them yet.

   AI levels are coded to be within +-2 of the player's level in order to maintain scalability.


                      -------Version Beta_1.00 Changes------

   - The game will now auto load your saved progress in single player mode 
     according to your player name and class chosen so you can pickup right where you left off.
   - The game will auto save your progress after each fight if single player is chosen.
   - Fixed bug where upon player reloading saved progress, the main stat of the player was visually wrong
     but worked correctly. The stat should display correctly now. 
   - Finalized all methods within images class to improve security.
   - Protected all variables within the Player class.
   - Alot of code cleanup.
   - Applied more descriptive headers to all class files.
   - Added level cap of 30 to the game.
   - Added game complete screen to the game.
   - Fixed Crit chance bug.
   - Fixed Hit chance bug.
   - Multiplayer versus battle now starts both players at level 15.
   - Players will no longer level when victorius in multiplayer battle.
   - Added cheat prevention and detection to file I/O operations.
   - To test the new win screen open your saved file and change the last number to 8780. Now re-login with same name      and class and win 1 game.
   - To test the cheat detection open your saved file and change the last number to 12000. Now re-login with same name and class.
     (The save file detects level increase out of range)
   

 Required Input Variables: 

   Number of players
   Player names
   Player class choices
   Player battle inputs
   Good Luck
