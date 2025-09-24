# Team Meeting 08.29
**_Date_:** August 29, 2025 <br />
**_Time_:** 9:00-12:00 PM <br />
**_Location_:** Discord Meeting  <br />
**_Objective_:** Discuss and assign tasks for Project 1: Minesweeper System Development. <br />
**_Team Members Present_:** Anna, Kusuma, Nikka, Nimra, Sophia <br />

**_Individual Contributions_:** <br />

* Anna:
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/46, https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/20
  * I implemented the Cell class to keep track of the generation of each Cell object and its properties. I also create temporary cell images for the initial implementation of the game.
  * Estimated Person-Hours:<b> 2 hours
  * Actual Person-Hours:<b>  2 hours
* Kusuma: 
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/18 (https://github.com/SAJacob7/Minesweeper_Group30_Project/tree/kusuma-gameClass), Game Class Integration (https://github.com/SAJacob7/Minesweeper_Group30_Project/tree/ksuma-gameClassIntegration)
  * I implemented the board for the Minesweeper game. I created the layout for the board, added the clicking feature, and also added additional UI elements. I also integrated all of the other function's into the Game Class code.
  * Estimated Person-Hours:<b> 2 hours
  * Actual Person-Hours:<b> 5 hours
* Nikka:
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/19
  * I created the settings.py file for game configuration, including loading assets, UI colors, grid sizing, and display settings. 
  * Estimated Person-Hours:<b> 1 hour
  * Actual Person-Hours:<b>  1 hour
* Nimra: 
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/21
  * I implemented the Grid class with Cell objects to build and display the board.
  * Estimated Person-Hours:<b> 2 hours 
  * Actual Person-Hours:<b> 1 hour
* Sophia: 
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/22
  * I created the unique/random bomb generation for the game. When the game starts, the bombs will be placed randomly. In parallel, I also worked on the UI for this game, such as creating the front page. Once everyone had completed their code and tickets, I helped with the integration of everyone's code. <br/>
  * Estimated Person-Hours:<b> 4 hours
  * Actual Person-Hours:<b> 4 hours
<br/>

**_Tickets Worked On_:** <br />
* https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/21
* https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/22
* https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/46
* https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/20
* https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/19
* https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/18 

**_Follow-Up Actions_:** Next team meeting scheduled for Monday, September 01. <br />

# Team Meeting 09.01
**_Date_:** August 01, 2025 <br />
**_Time_:** 10:00-12:00 PM <br />
**_Location_:** Discord Meeting  <br />
**_Objective_:** Continue working on Project 1: Minesweeper System Development. <br />
**_Team Members Present_:** Anna, Kusuma, Nikka, Nimra, Sophia <br />

**_Individual Contributions_:**  <br />

* Anna: 
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/46,  https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/25
  * I designed and created the final cell images for the game as well as the background image for the front page. I worked on the number generation for cells adjacent to the bombs. I also helped add UI components, such as the border around the grid, the column and row labels, and the flag and bomb counts. Lastly, I did refactor and cleaned some code.
  * Estimated Person-Hours:<b> 5 hours
  * Actual Person-Hours:<b> 7 hours
* Kusuma: 
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/28, https://github.com/SAJacob7/Minesweeper_Group30_Project/tree/kusuma-adding-retry-game
  * I designed and created the first click feature which ensured that the user's first click was a safe Click. I designed logic that would randomly generate the bombs after the user has clicked on a cell. The numbers would also get generated after the bombs were generated. Additionally, I ensured that no bomb was created/ generated in the cell where user clicked on. I integrated all of the recursive click changes and other UI components related to the game over screen into the Click First code. I also started the initial retry button screen to help with smooth user interface. Initially the correct number of bombs were not getting generated, I resolved this issue in this ticket. I also refactored/cleaned some code.
  * Estimated Person-Hours:<b> 5 hours 
  * Actual Person-Hours:<b>  6 hours
* Nikka:
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/27, https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/3
  * I created the "Game Over" page and implemented the map recursion feature so non-bomb adjacent cells are revealed on the grid. 
  * Estimated Person-Hours:<b> 3 hours 
  * Actual Person-Hours:<b>  3 hours 
* Nimra: 
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/29,  https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/38
  * In #29: I implemented flag functionality by allowing right-click to toggle a flag on a covered cell. The number of flags is limited to the total number of bombs and flagged cells cannot be covered until unflagged. In #38: I added a logic so that when the game ends, the bombs and flags are revealed appropriately. Correctly placed flags reveal bombs, while the incorrect flags are unflagged and display the "CellNoBomb" image.
  * Estimated Person-Hours:<b> 3 hours
  * Actual Person-Hours:<b> 5 hours
* Sophia: 
  * Tickets Worked On https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/34, https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/24, https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/48
  * First, I created the UI and the functionality for users to input the number of bombs they wanted to generate. This will give them the freedom to choose the difficulty of the game from 10 - 20 bombs. Then, I worked on revealing all the bombs when game is lost when the user clicks on a bomb cell. I added more UI updates such as sound and the retry button. I also created the "You Win" page and logic so that when the user clicks on all non-bomb cells, they win and it shows them as such. I fixed the bug so that the flag count is always shown in the HUD. Then, I worked on integrating our team's code and cleaning it up.
  * Estimated Person-Hours:<b> 6 hours
  * Actual Person-Hours:<b> 8 hours

**_Follow-Up Actions_:** Meet with our Scrum Master on Thursday, September 04. <br />

# Team Meeting 09.06
**_Date_:** September 06, 2025 <br />
**_Time_:** 2:00-4:30 PM <br />
**_Location_:** Discord Meeting  <br />
**_Objective_:** Continue working on Project 1: Minesweeper System Development. <br />
**_Team Members Present_:** Anna, Kusuma, Nikka, Nimra, Sophia <br />

**_Individual Contributions_:** <br />

* Anna:
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/44, https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/45
  * I worked on the Data Flow section of the document. I collaborated with Kusuma for the diagram portion since she worked on the Components section. I also updated my parts of the ticket documentation with the correct effort estimation, as well as proofreading other sections (primarily the Component) and finalizing the format of the document. I also refactored a bit of my code and added some comments.
  * Estimated Person-Hours:<b> 3 hours
  * Actual Person-Hours:<b> 4.5 hours
* Kusuma: 
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/44, https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/45
  * I worked on the Components section of the document, helped with setting up the Data Flow sections' content, and helped proof read and format document. I also updated my parts of the ticket documentation with the correct effort estimation.
  * Estimated Person-Hours:<b> 3 hours
  * Actual Person-Hours:<b> 4.5 hours
* Nikka:
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/44, https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/45
  * I worked on adding all the tickets for the person-hours estimates and actual section. I also gathered the hours for additional person-hours from group meetings and helped with part of Methodology section. 
  * Estimated Person-Hours:<b> 3 hours 
  * Actual Person-Hours:<b> 4.5 hours 
* Nimra: 
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/44, https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/45
  * I worked on the 'User Assumptions' section on the document by drafting an outline of game expectations, which then I then demonstrated/supported with carefully captured screenshots to illustrate the points made. I revised my sections of the ticket documentation with accurate effort estimates, while also proofreading other parts and finalizing the document format.
  * Estimated Person-Hours:<b> 3 Hours
  * Actual Person-Hours:<b> 4.5 Hours
* Sophia: 
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/44, https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/45
  * I worked on the Key Data Structures section of the document, while also helping proof read and set up the format of the document. I also did the Methodology section of the document and filled in my parts of the ticket documentation.
  * Estimated Person-Hours:<b> 3 hours
  * Actual Person-Hours:<b> 4.5 hours
<br/>

**_Tickets Worked On_:** <br />
* https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/45
* https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/45

**_Follow-Up Actions_:** Meet with our Scrum Master on Thursday, September 11. <br />

# Team Meeting 09.15
**_Date_:** September 15, 2025 <br />
**_Time_:** 10:00-12:00 PM <br />
**_Location_:** Discord Meeting  <br />
**_Objective_:** Comment and test Project 1: Minesweeper System Development. <br />
**_Team Members Present_:** Anna, Kusuma, Nikka, Nimra, Sophia <br />

**_Individual Contributions_:** <br />

* Anna:
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/47
  * I worked on finishing some comments with the code that I worked on, which was the Cell class. I also helped fix some minor bug issues, for example, fixing the bug that quit the game when the user clicked outside the grid.
  * Estimated Person-Hours:<b> 1 hour
  * Actual Person-Hours:<b> 2 hours
* Kusuma: 
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/47
  * I worked on refactoring the code and adding comments through out the Game class. After the completion of these tasks I assisted my teammates with other testing tasks.
  * Estimated Person-Hours:<b> 1 hour
  * Actual Person-Hours:<b> 2 hours 
* Nikka:
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/47
  * Commented the functions I created and assisted with game testing. 
  * Estimated Person-Hours:<b> <1 hour
  * Actual Person-Hours:<b> <1 hour
* Nimra: 
  * Tickets Worked On: https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/47
  * I worked on refactoring and commenting the code, specifically the components/function that dealt with "Flags" in the game. When I was done with my part, I did some game testing, and helped commenting for leftover functions.
  * Estimated Person-Hours:<b> 1 hour
  * Actual Person-Hours:<b> 2 hours
* Sophia: I worked on refactoring the code by splitting up the Cell and Grid class into two separate files. I also commented all the bomb generation code. I also tested the game and oversaw integration.
  * Tickets Worked On:
  * https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/47
  * Estimated Person-Hours:<b> 
  * Actual Person-Hours:<b> 
<br/>

**_Tickets Worked On_:** <br />
* https://github.com/SAJacob7/Minesweeper_Group30_Project/issues/47

**_Follow-Up Actions_:** Meet with our Scrum Master on Thursday, September 15 to demo our project. <br />
