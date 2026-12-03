!BEWARE OF CODE BUGS!

"AT" stands for AriesTerminal.  
"ATMF" stands for AriesTerminal Model File  

I finally fixed LOTS of issues and problems with AriesTerminal!  

###Change Log###  

- Fixed some issues  
 


-- ATMF --
ATMF is the new model format for AriesTerminal, It stands for 'AriesTerminal Model File'. It will be now used for every version of AriesTerminal after v0.0.9. I will come with 2 support modules; ATMFSM (AriesTerminal Model File Support module) and ATMFLaC (AriesTerminal Model File Loader and Creator). Every ATMF file is encoded with ATMF64, A version of Base64 with JSON things.  

-- Furture plans --  
- add STT (Speech-To-Text)  
- Music Generation and good code generation models.  
- Allow models to use Markdown style.  
- Add a "control the desktop" feature.  
- SVG vision models.  
- Muti AI chats, (Like: User: Hello AI1: Oh! Hello space there! AI2: I hate AI1, he's stupid)  
- MutiPlayer chats!  
- SVG Image Generation models  
- Role-play models.  

-- MutiPlayer chats --  
This feature is not out yet.  

MutiPlayer chats will kinda be a discord chat with ATMF AI models.  
Example:  

Bean's Computer Screen:  
Bean: Hello there markus!  
InterJunkLM: Hello there! I am nuclear creature.  
Markus ☁: how is your project going?  
InterJunkLM: how is your nuclear creature going?  
Bean: INTERJUNKLM! BE QUIET!  
InterJunkLM: INTERJUNKLM! BE nuclearism.  
Markus ☁: You need to fix these AIs.  

Markus' computer screen:  
Bean ☁: Hello there markus!  
InterJunkLM: Hello there! I am nuclear creature.  
Markus : how is your project going?  
InterJunkLM: how is your nuclear creature going?  
Bean ☁: INTERJUNKLM! BE QUIET!  
InterJunkLM: INTERJUNKLM! BE nuclearism.  
Markus: You need to fix these AIs.  

-- Role-play models --  
This feature is not out yet.  

Role-play models will have a "sense" of role-playing, like in the example below.  
Example:  
Bean: I wake up on my bed  
RolePlayLM: *The bed creaks as you get up, ready for your next adventure*  
Bean: *Walks to the dinner room*  
RolePlayLM: As you walk, A weird human-like creature comes up to you, It says "Hello there! Can you help me get home?"  
Bean: *Stops walking* Who are you?  

It will act more like an narrator and make a small story, then I'll make it so It fits a hidden life lesson in the story. Like: "Don't get into vans with people you don't know", ect.  

-- Music Generation and good code generation models --  
This feature is not out yet.  

Music generation and Working Code generation is hard. I want to keep the same fast TextGen engine but still have it generate useful and working code. And for Music generation, I'll just use the same TextGen engine but instead with numbers as notes and no text. Then it can still be fast and maybe generate nice music.  

Example of Code generation:  

Bean: I need help making a HTML game, can you make one?  
CodeLM: Okay, I'll just make a simple space game...  
[Simple space game code]  

And an example of Music Generation:  

Bean: make an remix of Hexagon force (Waterflame) from Geometry Dash. [base64 of Hexagonforce.mp3]  
MusicLM: Here, I made an 3 minute remix of the music "Hexagon force" by Waterflame. And thanks for the Base64, It helped me make remix of it  
the new base64 encoded .mp3 file here: [base64 of msuic-remix.mp3]  
Bean: I really like this music! Thanks! =)  
MusicLM: Thank you for being proud of my work! :D  

-- control the desktop feature --  
This feature is not out yet.  

This feature will allow models to interact with the OS, Like move the mouse pointer, or open an app, ect.  
Example:  

Bean: Can you open the app "firefox" for me?  
ControlDeskLM: Okay sir! [movepointer:"firefox"] [click]  
*Firefox opens*  
Bean: Thank you!  
ControlDeskLM: I'm waiting for your next command now!  
