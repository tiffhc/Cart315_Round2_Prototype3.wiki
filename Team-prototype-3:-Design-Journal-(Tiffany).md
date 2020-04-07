
***
Welcome to the Cart315-Prototype1 Round 2 (team) wiki!

# Design journal for my prototype 3 - 21/03/2020
### Pre-Playtesting 

## Thought process for how previous playtest results from individual prototypes inform the design of the prototype

For this week's prototype, we decided to incorporate the following elements of our individual prototypes:

* From my prototype: we decided to incorporate my AI characters from my prototype 3. However, we adapted it to become an enemy character that harms the player. Alongside the health bar, the enemy AI deals damage and reduces the health bar of the character.

* From Wenyue's prototype: we decided to include the escape component but with a different twist: you have to escape towards the inside of the maze. We also included the health bar system and the skybox shader. The environment's aesthetic was chosen to match the shader. 

* What's new in this prototype: we added the feature of a mini-map in order to help the player navigate the dark maze. We also coded a working game loop UI. We also included a aid mechanism (the carrot slows down the AI if the player lays it down so it collides with the enemy). 

We aimed to create a beautiful but stressful inwards escape maze game. 

## Design question to be answered by the prototype

My design question this week is repurposed from my prototype 3 (as the enemy AI was repurposed for this team prototype) and I am questionning if my enemy AI's presence causes stress and a tense gameplay despite the atmospheric and supposedly beautiful environment?

## List of questions for playtesters

* Did the fact that the maze was dark add tension to the "escape towards the center" experience? (Question about ligthing)

* Is there anything that you would like to change to the enemy AI? Would you like to be able to attack them instead?

* Would you like to be able to eat some asset that gives you health back throughout the game rather than slowing down the enemy AI?

* How has the mini-map impacted your experience with the game? (Being able to see the treasure, being able to see the AI but not being able to see the maze). 

* Would you like more levels to this maze?

* Is there any other special items apart from the carrot that you'd like to be able to use (what other abilities for the player do you want to see)?

### Post-Playtesting

## Notes from playtesting

* For most playtesters, the source of tension came from the AI bunny that was chasing name rather than the "dark" atmosphere. One of the reason might be because the atmosphere and the lightning were not dark enough to create a noticeable difference and impact. 

* Most playtesters mentionned that they do not think that attacking the AI is required, however, they did suggest a bunch of other ideas such that we re-enable the jump of the player so that they can jump above the AI enemy or that the AI could have some variety such as detailed animation of its movement. The feedback that stood out was adding a sound effect that is triggered when the AI is closer to the player (rather than sneaking up on the player).

* There was a mix in feedback regarding the assets to give health back to the player. Some believed that the balance between the AI damage and the player's abilities to run away was good, whereas others though that having an to revive health would better. 

* Some ideas for potential assets were a trap asset (trap the player or the AI), regenerate health back and take no damage for a certain period of time. 

* The mini-map was also a mixed feedback, as some found it was useless since the layout of the maze cannot be seen on it (you can only see the coloured icons that represent the player and the enemy AI). Others found that it was cluttering the UI screen. Finally, some playtesters did mention that the mini-map does add tension, but that they could not see which direction the player was facing. 

* Playtesters suggested to extend the maze rather than having another "level". Some mentioned that the maze made them dizzy and seemed somewhat plain.

## Reflection on result of playtest
Upon a call to discuss the changes we'd implement for interative 1 with my teammates, I gathered that:

*We would adjust the maze's shape to allow more darkness and perhaps have a level where the top was covered (therefore resulting in a maze in total darkness). The narrowness of the maze partially caused some tension and dizziness for players and thus, we are planning to implement the iterative with a different maze shape that is wider with two levels connected that would require puzzle solving. Depending on how wide the maze is, we may add decorative assets inside it to make it less plain. An idea we had were a portal/mirror that would teleport the player into another size of the maze. 

* For now, we do not plan to make any further adjustments to the AI enemy. However, we might consider for further iteration to add a sound to notify the player that the AI is getting closer. 

* We do intend on including more assets for the player to interact with and use such as a health regeneration potion. We also want to correct the daikon so that rather than slowing down the AI, it freezes the AI enemy. Then, we might consider changing the daikon into an ice asset to represent the appropriate effect that it will have on the AI enemy(it will "freeze - ice" the AI). 

* The assets we intend to add are the regenerate health back (the potion) and the asset that makes the player take no damage for 3 seconds (the shield). 

* Make some adjustments to the mini-map so that there would be a direction (a pointer or something) to indicate which direction the player would be facing. Also, ensure that the sizing of the UI is appropriate throughout the entire game plane and that it does not seem cluttering. 

* There are some fixes to the UI, such as the start screen sizing as well as the colour of the player's health bar when its low (change it to red) 

* There are also some code bugs to adjust for the next iterative 1 such as the player control's pickup as well as the navmesh baking for the new maze to be implemented. 