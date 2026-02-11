# User Flow Diagram

![PopReflex](https://github.com/user-attachments/assets/f45dbdf8-3bba-4952-9183-eecb09c936ca)



# Main Menu Screen  

![image0](https://github.com/user-attachments/assets/2566b8e1-31b2-46f3-929b-a2681a5eb473)


### Main Menu Scenario
* When the application starts, users are presented with the home-screen, including the title, settings, achievements page, options to load new or saved games, as well as an option to quit the application.  
* Background image of the home-screen is scenery resembling the game's environment.<br>

### Main Menu User Action
* To open the game, user starts the application on their computer.
* Inside the main menu, users can click the settings box
* Users can click the achievements box in order to view achievements page.

### Main Menu System Reaction
* The game loads up assets/resources and brings user to main menu.
* After the settings box is selected, the settings window will open in front of the main menu.
* When the achievements box is clicked, the achievements page will open in front of main menu screen.

<img width="681" height="245" alt="Screenshot 2026-01-29 232705" src="https://github.com/user-attachments/assets/247923ae-13f7-49be-93d7-25bc178e3b0b" />

### Load Game Scenario
* Users can load game files from previous sessions if they were saved prior to exiting.
* When the user clicks on load game, a pop-up appears in front of the home-screen showing save information.  
### Load Game User Action
* The user can select "Load Game" from the main menu.
* If there is a saved file, the user must confirm to load the game.  
* If there is no save file, the user must confirm to create a new save.
### Load Game System Reaction
* Once the user clicks on "Load Game", the system displays a pop-up window prompting if the user wants to load their previous save file.
* If no save file is found, user is prompted to create new save.<br>


<img width="682" height="280" alt="Screenshot 2026-01-29 232606" src="https://github.com/user-attachments/assets/c073f9c0-9c1b-4b55-9392-503c83f74ae0" />

### Save Found Scenario
* Users can load a new game if they have not created a save file, or if they want to start their progress over again.
### Save Found User Actions
* Users can select "New Game" inside of the Main Menu page.
* If a save file is found, users can confirm the save, and override the old save file.
### Save Found System Reaction
* If user selects new game, it must determine if the user has a previous save file.
* If a save file is detected, the user must confirm to override the previous save file in order to create a new game.

<img width="686" height="244" alt="Screenshot 2026-01-29 232634" src="https://github.com/user-attachments/assets/47cdb75a-7838-4a4c-9590-da334d3fb0be" />

### Save Not Found Scenario
* If the user selects "New Game" from the Main Menu screen, they may not have a previous save state available, therefore the game can automatically start a new game. 
### Save Not Found User Actions
* The user selects "New Game" from the Main Menu Screen.
### Save Not Found System Reaction
* If no save state is found when a user prompts to create a new game, a new game is automatically loaded up.<br>

<img width="668" height="257" alt="Screenshot 2026-01-29 232644" src="https://github.com/user-attachments/assets/ece392fb-5e0f-491e-8e2b-f37a06feb233" />

### Quit Game Scenario
* Users can exit the application by selecting the "Quit Game" option. Once confirmed, the application will shut down.

### Quit Game User Actions
* The user selects "Quit Game".
* Once prompted to confirm, user can select "Yes" or "No" in order to close game or return to main menu.

### Quit Game System Reaction
* Once the user selects "Quit Game", the system displays a pop-up which asks the user to confirm the quit.
* If user confirms quit and selects yes, the system closes down the application. If they select no, the user is returned to the main menu. 

Prototype made by Shane Gilchrist  

# Pause Menu  

![image1](https://github.com/user-attachments/assets/c7949a28-1515-4a22-baa2-3823303d666f)

### Pause Menu Scenario
* If the user presses the pause screen key during the game, a new window displays the Pause Screen. This includes the Pause Screen title, and five options to continue, save, exit the game, access the achievements page as well the setting's page.

### Pause Menu User Action
* User presses the pause screen key while the gameplay is running.
* In the pause screen, users can select continue game to return to the gameplay screen.
* Users can click on the setting's box inside of the pause menu to access the settings window.
* Users can click on the achievements box to access the achievements page.

### Pause Menu System Reaction
* Once user presses the pause screen key, the pause screen menu will display and the gameplay will freeze.
* If the user selects "Continue Game" inside of the pause screen, the screen switches back to the gameplay screen, and the gameplay resumes from current state.
* Once the user clicks the settings box, the settings window will open in front of pause screen.
* The achievements page opens up in front of the pause screen if the user clicks on achievements box.

![20260131_222502364_iOS](https://github.com/user-attachments/assets/30ff8c5a-d528-4e9b-a1eb-bbc532734420)

### Save Game Scenario
* Inside the pause screen, the user can select, "Save Game" in order to save all progress up to and including current game state. This can be used to access and load previous games during new sessions. The user can save their game for the first time as well as override an existing save state. Users are always prompted to confirm the save.

### Save Game User Actions
* While on the pause screen, users can click "Save Game" if they want to save their current progress.
* Inside of the confirmation prompt, users can select "Yes" or "No" to confirm the new save.

### Save Game System Reaction
* One the user selects "Save Game" the system displays a pop-up which states the date of the last save preformed. It also asks users to confirm if they would like to save the current state of the game.
* If the user selects "Yes", the current save state, if any, is replaced with the new data for the current game state. Once saving is successful, confirmation is displayed and the user is returned to the pause screen.
* If the user selects "No", the pop-up closes, and the user is returned to the pause screen. No modifications to the save file/state are made.

![20260131_222502364_iOS 1](https://github.com/user-attachments/assets/3a37d586-7471-4eff-8704-0b2b7a80e11e)

* If the user clicks on exit game, a pop-up appears which warns users to save any progress before they exit to the main menu.  
* If users select yes, they are sent to the main menu. If they select no, they are brought back to the pause menu.<br>

Prototype by Shane Gilchrist   

# Achievements List Page  

<img width="720" height="480" alt="Screenshot 2026-01-26 001517" src="https://github.com/user-attachments/assets/d6ca20c4-2f32-47b3-9b4f-ae5759d4ebb9" /><br>
* Menu Screen

<img width="720" height="480" alt="Screenshot 2026-01-26 001552" src="https://github.com/user-attachments/assets/f761fcc8-9cc2-47fc-88ba-48cb6d077133" /><br>
* Achievement Specifics

<img width="720" height="480" alt="Screenshot 2026-01-26 001527" src="https://github.com/user-attachments/assets/08d8ad7a-e1e5-426f-85c0-f30723e3aafb" /><br>
* Scroll Bar Utilization

### Scenarios
* When the user opens the achievements page, it will automatically display the page title, all achievements in alphabetical order, and a back button.
* Uncompleted achievements have icons with '?' symbols to identify incompletion, a visible title which hints at the specific achievement criteria, and space for an achievement description once the achievement is completed.
* Once achievements are completed, their icons will be replaced with pictures that reference/correspond to the achievement. Their titles will still be visible as well as their description text which will now be visible.
* Users cannot interact with the actual achievement sub-box.

### User Actions
* Users can utilize the scroll bar to see achievements at the end of the page.
* The back button can be used to immediately exit out of the achievements page.

### System Reactions
* At first all achievements are incomplete, therefore only the title is visible to see inside of each achievement sub-box, icons are '?' symbols, and there is no description. Though after achievement completion, the icon and description will immediately be visible to users.
* If a user clicks and drags along the scroll bar, the achievements page scrolls down to the desired location up to the end of the page.  
* Once the back button is clicked, the achievements page immediately closes.

Prototype by Shane Gilchrist









# Setting's Page

![166ef9af-02cc-4720-ba46-a3d2b3f079a8](https://github.com/user-attachments/assets/52d58201-801d-4f33-ac8c-aba126696c31)

## Scenario

### Setting Page
* User wants to change the sound volume so the user click either the "+" or "-"
* User wants to change the controls of the game so the user clicks on the controls button
* User wants to change the resolution of the game so the user clicks the resolution button
* User wants to change the difficulty of the game so the user clicks one of the 3 options (easy, medium, hard)
### Controls Pop Up
* User changes their controls
* User closes pop up 
### Resolution Pop Up
* User choses one of the resolution options
* User closes pop up 

## User Actions

### Setting page
* Clicks the “–” or “+” buttons to adjust sound
* Clicks the Controls button
* Clicks the Resolution button
* Clicks one of the difficulty options (Easy, Medium, Hard)
* Clicks the “X” button to exit the settings page
### Controls Pop Up
* Clicks a key bind they want to change
* Presses a new key to assign it
* Clicks the “X” button to exit the controls page
### Resolution Pop Up
* Selects one of the three resolution options
* Clicks the “X” button to exit the resolution page

## System Reactions

### Setting page 
* Increases or decreases the game’s sound level
* Opens the Controls pop up
* Opens the Resolution pop up
* Updates and applies the selected difficulty level
* Closes the settings page and returns to the previous screen
### Controls Pop Up
* Highlights the selected key bind
* Updates the key bind to the newly entered key
* Saves the updated control configuration
* Closes the controls page and returns to the settings page
### Resolution Pop Up
* Applies the selected screen resolution
* Updates the display to match the new resolution
* Closes the resolution page and returns to the settings page



Prototype made by Jovani Rivera-Hernandez






# Combat Screen

<img width="800" height="1100" alt="Combat Prototype-1" src="https://github.com/user-attachments/assets/4f2bf1ce-b9b5-43fa-8208-824e2070bae4" />

## Scenario
* User presses esc key and the game pauses and brings up the pause screen
* User creates action queue, the game follows the queue
## User Actions
* Esc to pause
    * Go to pause screen
* Player Can queue actions to occur during turn
* Attack
    * Costs 1 ENG to attack, damage based on ATK stat
* Recover
    * Costs 3 ENG to recover health, amount based on DEF and MAG
* Change class button
    * Changing class costs 1 ENG
* Charge
    * Option to Skip turn and regenerate extra ENG instead
* After Player turn enemy attacks
* Enemy stats(ATK, DEF, AGI, MAG) change based on area
    * First stage, lower stats, Second medium, Third high, boss highest
    * Three enemy types per area will determine the dispersion of the stats between ATK, DEF, AGI, and MAG
## System Reactions
* Esc brings up the pause menu
* Combat occurs, user chooses actions for turn
    * End turn button starts dequeuing
    * Options to add to turn queue: Attack/recover/Charge/Class change
* Attack
    * Removes 1 ENG and calculates attack based on the current class
    * Adventurer Class - ATK 2, DEF 2, AGI 2, MAG 2
        * Slider/timing mini-game
        * Slider will move back and forth, User must click at the green 
        * There will be a success range with a perfect section, and a success section, perfect will be a  strong attack, good will be a standard attack
    * Knight Class - ATK 3, DEF 5, AGI 2, MAG 2
        * Slider/timing mini-game
        * Slider will move back and forth, User must click at the green 
        * There will be a success range with a perfect section, and a success section, perfect will be a  strong attack, good will be a standard attack
    * Mage Class- ATK 5, DEF 1, AGI 1, MAG 5
        * Typing mini-game
        * Success is based on speed of typing and accuracy of spelling, a misspell will fail the attack, no backspacing
        * There will be a time limit the fails the check if the time expires
        * Quick typing will cause a stronger attack
    * Rogue Class - ATK 3, DEF 3, AGI 5, MAG 1
        * Higher lower mini-game
        * The system chooses a number, then selects the range either equal to or higher than, or equal to or lower than that number. 
        * If player is in successful range, it is a good attack, if on the number, then a strong attack
* Certain enemies are more likely to choose higher or lower numbers, which will be hinted at through NPC dialogue
* Recover
    * Removes 3 ENG and restores 
* Charge
    * Removes 0 ENG a charge only occurs if the user presses end turn 
* Change class button
    * A popup will appear with 4 options, Adventurer, Knight, Mage, and Rogue
    * “???” will be shown for classes that are not yet unlocked. 
    * When a class is chosen the switch will be stored in a queue along with other actions
* Combat ends when either player or enemy dies
    * If player dies, goes to death screen

Prototype made by Jonathon Krajeski


# Main Quest
![IMG_3965](https://github.com/user-attachments/assets/f6a5d944-83d7-4559-ab11-5547520fe345)

* The main quest will be similar to Side Quest as well, and will be apparent and will automatically update after each story's progressive checkpoint is manually made. 
* The Main quest will pop up on the User screen whenever it is first introduced as a prompt Text on the screen. 
* The User forgets to talk to the NPC that provides the quest. The user will receive the main quest automatically when progressing through the first stage. 

### Scenarios
* User completes a step of the main quest, then a new step statement will appear in the main quest, directing the user to a new stage.
* User can click on the main quest section in the pause menu, allowing a full description of the main quest and the step the user is at, and the NPC interaction with the user. 

### User Actions
* The main quest is usually non-interactive unless in the pause menu
* The main quest can be clicked on the right side of the pause menu

### System Re-Action

* Main quest when clicked; it will drop a mini pop-up box of text about the main quest. 

Prototype by William C


# Side Quest 
![IMG_3967](https://github.com/user-attachments/assets/39045906-a8de-4bbe-a5b2-296464774d9d)

* Similar to the main quest but slightly lighter in font,  with a question mark(?) to signify a difference from a star to the Main quest.
* The Side quest is only obtained by Non-Player characters in the game. 
* Side quests would not be apparent or deliberately known to the user when first acquired.


### Scenarios
* User selects one of the side quests in the pause menu, and it prompts up a mini box, showing a short description with any NPC interactions to refer to.
* User completes the last step of the side quest, and it will disappear from the main quest area in the user screen while playing through the game and the pause menu. 
* User did not receive a side quest when choosing the right options for an NPC. The System will check the NPC's dialogue response to the user, and if the user did not receive a negative response. Then the NPC will still provide the chance of giving the user a side quest. 
* If the POI did not provide a side quest for the user due to a bug. The system will validate the user input if they have interacted with the POI. Always providing the user with an option to receive the side quest. 

### User Actions
* User clicks on the side quest area in the pause menu

### System Re-Action
* The Side quest full description will pop up into the user screen as a mini pop-up, showcasing the full description from the NPC's interaction with the user. 

Prototype by William C

# NPC
![IMG_3966 (3)](https://github.com/user-attachments/assets/06358075-8a3d-4688-87a6-7ab0feb377fc)



### Scenarios 
* User interacts with the NPC, It props up a dialogue box in front of the main screen showing text related to the stage and event.
* User forgets information from the NPC, so they interact again, and the NPC will give a shortened but direct dialogue to emphasize what was said. 
* User did not talk to an NPC in a previous stage. They would not be able to interact with the NPC again due to their moving on.
* The User exits the game while talking to an NPC. The NPC dialogue will reset their dialogue due to the crash of the game.  

### User Action

* Using the interact button; user can click and skip dialogue if they have played the game before
* User can re-interact with the NPC, allowing them to see the dialogue again. 


### System Re-Action

* The NPC will show the prompted dialogue manually made for the user.
* The NPC once interacted again and forward from then on after the initial interaction. They will provide a shorter and direct prompt for the user to quickly remember the main takeaways from the NPC.

Prototype by William C





# In-Depth Dialogue(Optional) 
![IMG_3964](https://github.com/user-attachments/assets/1c87ec89-f10e-4974-9938-e83d08efa715)

* The additional feature will have the user have an additional dialogue option that will allow the user to interact with the NPC AI(either illama for local build initially, or will go for Claude or Gemini) 
* The User will have their action be manually inputted by their own imagination, and the AI will check for keywords and output a filtered response that will either give them a hint towards the main objective or be a comedic statement. 
* The user inputs a response that is unable to be understood by the AI. The Game will provide a default response according to the NPC's dialogue. 

### Scenarios 
* User inputs a certain response to the NPC, and the NPC will interact with them, giving them a positive or negative response to the user's response. 
* User enters a response, and it is considered a negative response, denying the user the chance to receive an item from the NPC. 

### User Action
* User can select default prompts, manually added, or an additional text box that the user can add their own response to the NPC. 

### System Reaction

* The NPC or AI will return to the user either a generated response to the user's unique statement or the closest response first if it's a certain degree of similarity to the defaults. 

Prototype by William C

# Stage Maps

* Starting Cave Substage

<img width="720" height="480" alt="starting_cave" src="https://github.com/user-attachments/assets/de7ae7b5-f162-4de0-b4da-cb002191fdb5" />

* Stage 1

<img width="720" height="480" alt="Wild_West_Stage" src="https://github.com/user-attachments/assets/04bcc570-9a4f-4b97-87e4-77ef0290fe95" />

* Stage 2

<img width="720" height="480" alt="Wonderous_Land_of_Magic" src="https://github.com/user-attachments/assets/78b8227c-513e-4443-a6b7-a7ca38135077" />

* Stage 3

<img width="720" height="480" alt="lava_city" src="https://github.com/user-attachments/assets/f17b1790-3682-40e6-aa76-4fb1e1886537" />

* Boss Substage

<img width="720" height="480" alt="Long_Line_O_Doom" src="https://github.com/user-attachments/assets/a299a0e0-01a0-499b-9f57-f0966ba65291" />



* There are at present 5 stages, 3 main stages, the starting stage, and the boss stage.
* Each stage has several main areas to explore and different items and enemies to find and fight.

### Scenarios

1. User walks around stage using WASD and the system makes the camera follow the avatar while also passively calculating encounter chance every 3rd tile.

2. User collects objects around the 3 main stages by walking into them (3 class collectibles, 1 boss unlock collectible per stage) and the program removes the object from the map and adds them to the players found objects. System also calculates every 3 tiles if there is an enemy encounter with 0 being no enemies and 1-4 being an enemy encounter of equal amount.

3. When player reaches end of stage, system sends player to next stage unless it's the stage 3 to boss stage transition which system then checks if all boss unlock collectibles are collected.

### User Actions
1. User utilizing WASD is able to navigate the different stages.

2. User walks into barrier object such as walls, trees, crystals.

3. User walks into class collectible or boss access key.

4. Player reaching exit at the end of the stage.

### System Re-Action
1a. The camera follows the player avatar to ensure the character remains in frame.

1b. Random chance to encounter enemies of different types and amount based on stage and weighted percentages, with 3 different types per stage and encounter amounts ranging from 0-4. Only occurs on the 3 main stages.

2a. Prevents avatar from moving over or past barrier object.

3a. Collectible object gets removed from world map and gets registered to a counter that can be seen through achievements. 

3b. In the event all 3 class collectibles for the same class are picked up, unlock that class. 

3c. In the event all 3 boss unlock items are collected gain access to the boss stage from stage 3.

4a. Player avatar proceeds to next stage.

4b. In the event player does not have all 3 boss unlock collectibles prevent access to boss stage from stage 3 and informing player how many boss unlock collectibles they are missing.

Prototype by Austin C.