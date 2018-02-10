# Product Overview

PartyGames is a web app that hosts games that a group of people can play together in person. Players participate in the games using mobile phones, tablets, laptops, or any other device with an internet connection and a web browser. To start a game, one player creates a game on the server, and receives a “room code.” Other players enter the room code to join the game, and the game begins. Throughout the game, players can see game instructions, scoring, and questions on their devices. They can respond to questions and other prompts on their device. Essentially, the mobile devices replace physical game boards, cards, pen/paper, etc. that are used in many party games, making playing games at a party much easier and hassle-free. Our goal is to encourage more people to spend quality time together in groups by playing these easy-to-use party games on their devices, rather than spending their time using their devices alone. 

# Minimum Viable Product

These are the features that we have determined to be completed for our Minimum Viable Product.

## Server
### Home Page
* The server displays an home page where players can create or join games
* ### Creating Games
  * One player can go to the home page to create a game
  * A form displays with a simple text box for inputting a room code and a submit button
  * The server processes requests and returns to the screen a randomly generated room code that other players can use to join the game
  * A “Start Game” button appears
  * The server shows any game instructions to the player
* ### Joining Games
  * Other players can go to the home page to join a game
  * A form displays with two simple text boxes for room code and name and a submit button
  * The server processes requests and returns to the screen a message that the game is waiting to be started
  * The server handles any errors with incorrect room codes and shows corresponding error messages to the player
  * The server shows any game instructions to the player. This is done to prevent another ready button having to be pressed on the game start screen and holding up the game further.
### Game Start
* The server creates a new game object with all of the corresponding game fields
* The server prompts players for data needed to start the game
* The server processes the data submitted by players and starts the first round
### Round management
* The server manages the turn swapping between teams
* The server prompts players with questions, and keeps track of which questions have been asked
* The server collects any answers from players and stores them in the database (this is a general feature that would not be required in FishBowl)
* The server increments team score appropriately (for FishBowl a player would increment the score)
* The server displays scores to players
* The server displays standings at the end of each round
### Finishing the game
* At the end of all rounds, the server declares the winner and displays the screen
* The server gives the option to click a button to play again
### Miscellaneous
* Acquire/build server, have non-local matches

## Client

### Home Page
* Players can navigate to an home page to create or join games
* ### Creating Games
  * The player creating the game enters their desired username into a text box, and clicks submit
  * The player receives the room code needed to allow others to join the game
  * The player sees any game instructions
* ### Joining Games
  * Players joining the game enter their desired username and the room code into text boxes and click submit
  * Players see success or error messages depending on the correctness of their room code
  * Players see a game waiting message
  * Players see any game instructions
### Playing Games
* User sees any relevant information to the game being played on their device.  IE:  Whose turn it is.  What type of round the game is currently in.  Answer field for responses.  Etc.  This will change depending on the party game.
### Ending Games
* User sees game winner, final scores etc. as well as two buttons to either replay the same game or return to the home screen.



# Supported Games
## Fish Bowl Game
### Phase 1:  Submission. 
* Client:  All users see a submission box.  They can submit as many answers as they desire until the host starts the game.
* Server:  Collects all responses and adds them to the running game object.  They will be accessed randomly at later stages in the game.
* Host determines a theme, but server gives helper text (idea suggestions). Host tells the other players the theme, they can choose whether or not to focus their submitted ideas around it
### Phase 2: Game Rounds
* Client: Two types of screens will be shown
  * Leader screen:  Initially shows a start button. When the start button is pressed, the timer begins. Will show the word they are trying to get their team to guess.  They will also have a button they can click to add a point and get a new word, as well as a skip button that they can use 3 times per turn without adding any score. Their screen will also have a short explanation of the round type at the top.  Round one will be Description Round.
  * Participant screen:  Only shows the name and description of the round type.  
If it currently is not your team’s turn, all of that team’s screens will say, “wait for your turn”, or something similar.
Maybe have client screens always show the team scores at the top
  * Show timer on all client screens to indicate when it switches to the next team
* Server
  * Activate all the clients for the team that is up.
  * Keep track of which team’s turn it is as well as which round type is happening.
  * For each round cycle through players and select a client to be the leader. Allow for leader interaction with adding points and getting new words.
### Phase 3: End Game
* Server
  * End the game.  Place players who click on replay into a new game.  
* Client
  * Show winning team and scores on all clients.
  * Have a button to replay and another to return to home page. 

## Story Cubes?  This could potentially be an easy and fun game to add, but should probably not be considered until fish bowl is completed.  Server architecture should be made with the idea in mind of supporting multiple game types.  
