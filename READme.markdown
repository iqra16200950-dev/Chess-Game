*Chess Game*
heya internet traveller,welcome to the readme !
I coded a browser-based chess game built using HTML , CSS and javascript.This proect recreates a playable two playe chessboard where players can select pieces ,see the availablemoves ,capture opposing team and as in irl chess take turns as white and black . Heres the playable link : https://iqra16200950-dev.github.io/Chess-Game/

*What is this project for*
Its a chess game that runs directly in the browser without requiring anything more.I share a lot of passion in chess and this was mainly made to help me practise and have familiarity with the movements and more  which will help me become a lil better than i am now lol. The chessbard was created using HTML elements with each suqare given and id based on its row and position and the pieces are represented by text identifiers. I alssoooo learnt how the javascript replaces the text identifiers with the corressponding pieces which lowkey felt like magic to me .

*Why i built this*
In simple terms i like torturing myself lol... but seriously tho , i wanted to practicemy javascript skill by making something a lilcomplicated ,cus like  in chess every piece has different  movement rules nd the board shud alsokeep track of positions ,turn need to altenate and moving one piece effects what moves are possible next.Instead of using a library ,i wanted to deeply annoy myself (and learn ofc) how the logic cud be built and this was definitely frustrating but when it all came together I WAS ECSTATIC .

*How this fits together*
 html gives it structure , like squares represented by a .box element and has an id ,which helps placing starting pieces appropriately,it containes headings ,the ids ,reset button and i think thats it .

 css was used to basically control the boards layout and appearence, so it used flex and grid layouts and each square was given a fixed size ,it also includes media queries so the board & pieces can shrink on smaller screens .The background,shadows ,heading,and sum responsive rules  were written here.

 JavaScript is what literally made the project playable ,it inserts images , creates the checkboard patten and the most importan thing - the movement system of pieces is handled here . it contained the logic which accounts pieces for movement ,possible destinations ,and once a valid position is clicked the piece moves. and also the switch from black to whites turn was written here .

 *Hardships i faced*
 The movemen logic pissed me off so bad ,cus every chess piece behaves differently so i had to like account for a million different cases . Pawns were sooo tricky .Overall the js part was hard to figure out and i definitely wud like to thank google and a like a thousand youtubers online <3.

 *what i learnt*
 Most cool thing for me was learning how to manipulate HTML element using js ,adding and respondin to click event and dynamically change elementt contents and styles.
 Most importantly i learnt that making a BASIC game like this requires a lottt more tha i predicated .because making evry interaction behave predictably and connecting all the individual pieces of logic into one system was definitly the most difficult part . but hey , at least i learnt something new.

 if i ever update or work on it more , i definitly wanna add in higher rules like En passant ,castaling ,check and checkmate detection ,pawn rpomotion, move history and what i dread as a chess player , the inevitable chess timer. but for now , this is to just practice and get used to pieces , their movements and their values..I wud also like to credit The youtube channels** ArrayOfSilicon and CydexCode** . these HIGHLY have impacted my learning and though im a beginner and im still in my tutorial phase , im really happy to hve learnt thru a step by step showcase of code and logic, like tbh it helped me understand soo much more .And also google lol cus at a lot of steps i had to check what it means and what id does .  

 In conclusion , i lowkey suffered ,but yk how they say "No pain , No gain". the gain was worth the pain so yay. Enjoy mah project !
