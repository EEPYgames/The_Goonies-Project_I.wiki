## INDEX

- [Game workflow](https://github.com/EEPYgames/The_Goonies-Project_I/wiki/UI#Game-workflow)
   - [Stage Clear](https://github.com/EEPYgames/The_Goonies-Project_I/wiki/UI#Stage-Clear)
   - [Game Over](https://github.com/EEPYgames/The_Goonies-Project_I/wiki/UI#Game-Over)
   - [End of the game](https://github.com/EEPYgames/The_Goonies-Project_I/wiki/UI#End-of-the-stage)

- [HUD analysis](https://github.com/EEPYgames/The_Goonies-Project_I/wiki/UI#HUD-analysis)

- [UI navigation map](https://github.com/EEPYgames/The_Goonies-Project_I/wiki/UI#UI-navigation-map)

# Game workflow

## Start Screen

When opening the game, the first element to appear on screen is the Konami logo appearing from below with a transition moving it upwards with a blue background as seen in this image. By just waiting, the next screen will appear.

![image](https://github.com/EEPYgames/The_Goonies-Project_I/assets/159777685/137954b3-ff2b-4266-af08-d4d3423cc213)

The next screen to appear is the game title with the year of lunch and the Konami copyright symbol, below that, we can see the following text "The Goonies™ is a trademark of Warner Bros. Inc.", and at the bottom "©1985 Warner Bros. Inc. All rights reserved." All the elements of this screen appear with no animation.

![image](https://github.com/EEPYgames/The_Goonies-Project_I/assets/159777685/0736ef2f-d8f5-44e8-a6ee-4b490d473976)

Afterwards, the first sequence of the game appears, where the Goonies form a line on the center of the screen and are later kidnapped by the villain.

![image](https://github.com/EEPYgames/The_Goonies-Project_I/assets/159777685/3448050c-9092-4840-a39d-b7c8db254792)

Then, an image very similar to the one previous to the sequence appears, the only difference being some twinkling text at the bottom of the screen which reads "Play Start".

![image](https://github.com/EEPYgames/The_Goonies-Project_I/assets/159777685/99cca1ca-4443-4b4c-be0a-a2bf1ae1b6e0)

Finally, an image with the current stage appears.

![image](https://github.com/EEPYgames/The_Goonies-Project_I/assets/159777685/ed89ac90-b181-4186-bb13-07bc222eb803)


## Stage Clear

Every time a stage is completed, a sequence very similar to the one at the start of the game will appear.

![image](https://github.com/EEPYgames/The_Goonies-Project_I/assets/159777685/4e3ffc7d-8214-4741-9fd4-6e8b59da862d)

After the sequence, a key word appears on screen so that the player can continue the game from that point at any time.

![image](https://github.com/EEPYgames/The_Goonies-Project_I/assets/159777685/8cdd95ca-44aa-4b97-996e-3fa8d4cbfded)

Lastly, the number of the next stage will appear on screen.

![image](https://github.com/EEPYgames/The_Goonies-Project_I/assets/159777685/c7adcb0a-fdce-4978-9259-ea425d1a397e)

## Game Over

When the player's HP gets to zero, a game over screen will appear

![image](https://github.com/EEPYgames/The_Goonies-Project_I/assets/159777685/d714991f-9bbf-43dc-a298-6f280dba4f90)

After the Game Over screen, the player will be redirected to the start screen.

## End of the Game

When all stages have been cleared and all of the Goonies have been rescued, the final screen will appear.
This final screen consists of a variation of the sequence of the start of the game, but this time, instead of the villain kidnapping the Goonies, he is punched in the face and all the Goonies celebrate. 
A text saying "Good Enough!" appears on top, then it changes to "Goonies!" and it finally changes to "The end".

![image](https://github.com/EEPYgames/The_Goonies-Project_I/assets/159777685/d6346b31-6dcc-4a7d-84bf-7716a172cbfc)

# HUD analysis

![GooniesScreenshot](https://github.com/EEPYgames/The_Goonies-Project_I/assets/159777685/57004d0f-2a7d-43b8-81b1-b661f15f60f2)

**_Red:_** At the top, the high score is indicated (HI) and below the high score, the current score is indicated.

_**Yellow:**_ At the top we can see the health bar (VIT) and below the experience bar (EXP).

**_Blue:_** It indicates the scene (left) and the screen (right) the player is in.

_**Green:**_ It shows the objects the player has picked up.

**_Pink:_** It shows whether the player has a key or not (only a single key can be carried at a time).

_**Light Blue:**_ It indicates how many of the Goonies have been rescued in the current stage.

# UI navigation map

![GooniesUINavigationMap](https://github.com/EEPYgames/The_Goonies-Project_I/assets/159777685/989a8a0f-0eed-4409-be85-95d400610d4d)
