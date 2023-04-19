# Iteration 1: Built on prototype 3, dialogue mechanism added
## Design hypothesis
Given the fact that some playtesters expressed that having prompts will be beneficial to their game experience, I would like to evaluate with this iteration if having NPCs communicating some prompts to the player will enhance their exploration of this mini open-world game? 
> In order to test my hypothesis, and in order to conserve the freedom of exploration, the dialogues with the NPCs are not mandatory to succeed the game. They will, however, communicate some rules of the game that players will otherwise discover after taking time to experiment with different artifacts.


## Questions for playtest:
1. How do you find the interaction with the Npcs?
2. Is there any point in the game that confuses you?
3. Are you actively searching for an NPC when you feel blocked?
4. Any other recommendation?


## Notes from playtest:
**Jack:** Went to the key without creating lilypad. Unlocked the underground but decided to stay on top for a while. Jumped to the underground by accident. Try to run to the top, but failed, then saw assistant 02, talked with the Npc and tried pressing f for the first time. Flew to the top and finished the game. Thinks the style of the models is good, makes it easy to see the difference to see objects. Likes the background.
> Response to questions:
Thinks the Npc helps, but also because he played a lot of platformers so it is intuitive to collect items and find a direction.
 
**Max:** Talked to assistant 01. Talked to the test Npc. Collected a key, and went underground, talked to the NPC then created lilypads to go to the top. Did not read what assistant 02 said about the flying mode. Went down again, knew the fly mode, and collected the last key. 
> Response to questions:
Likes talking to the NPC, separates the narrative and interactive part. >>Spot bug: on fly mode, should set the speed to 0 too when talking to the NPC.

**Lucien:** Explored first the platform without talking to the NPC, find a few lily blossoms, then talked to the NPC. Took the first key without creating lilypads. Then stayed on top and got the second lilypad. On the second game cycle, hesitated to go down.
> Response to questions:
Suggested doing an animation when instantiating lilypads.
Suggest making a platform on the underground to tell the player to go there.

**Alex:** Talked to the NPC and went on top by creating lilypads. Collected the key, then went down and talked to the assistant 02. Did not get flying mode at first, because did not know flying mode activates only after player has not creative energy. Found the flying mode after talking with assistant 02 again.
> Response to questions:
Thinks it is weird to fly after creating lilypad. When instantiating the lilypad, could add a paint quality. Have the lilypads melt after a certain time. 

**Felicia:** talked to the NPC, although instinctively decided to click on it. Then collected the first key and decided to stay on top. Fell on the underground by accident. Talked to the second assistant and went on top. Collected the second key and finished the game. On the second try, found the test NPC. When on top, did not purposely go to the underground this time. Likes the cartoon feel.
> Response to questions:
Thinks the UI could be more evident. Would be nicer to have an interaction button for the Npc so that it does not trigger the text again by accident. Suggest a different button to fly, because could collect all items and then have to spend all of the energy to be able to fly.

**Paola:** Talked to the virtual assistant, collected flowers, and collected the first key. From the first key's location, created lilypads to reach the second key's platform. All this without needing to go to the underground and succeed the game. On second try, did the same thing, but jumped to the underground by accident. Talked to the Npc, but decided to run to the top instead of flying.
> Response to questions:
Thinks the npc is useful, especially on the underground NPC, because otherwise could not know what to do. Suggested to make the flying condition more obvious.

**Margaret:** Talked to assistant and test NPC right off the bat. Got the first leaf(key) by creating lilypads, and went down. Talked to the assistant 02 and flew to the top.
> Response to questions:
Thinks talking to the Npc is useful, and makes it clear. Thinks the underground level is too easy. Could add a time limit once you get to the underground. Does check the ui to see how many points has collected. Agreed that the Npc can talk once and not after on the same level.


## Reflection on the result of playtest:
Overall, adding NPCs in the open-world map did give the players more time to focus on seeking for keys, and compared to the initial prototype, this time all players were able to understand that by collecting lilyblossom, they earn creative energy which will allow them to create lilypads, which are platforms to allow them to reach the keys on higher levels. Some players had trouble flying once they were in the underground because they did not read carefully all the directives from assistant 02. From my observations, this is partially due to the lack of time, as when players reached the underground, most of them only have 1 minute to complete the game, thus they were not paying too much attention to the text. Another reason is that since the NPCs are only talking about rules, it can gets boring to read them, as they already did the same thing with assistant 01. 

This shows that text elements are not the most powerful tool in the game to help players understand certain mechanisms. Having visual feedbacks is extremely important, as many playtesters expressed that having animation for interactions and property changes of certain game objects will direct them better. The dialogues can be useful, but when creating them, I should be careful to make them less boring. 

## What did you learn? If you were to continue working on the prototype, what changes would you make?
I learnt that directives shown in texts may not be the most "fun" to play, and it may not be as effective as I thought. As some part of the fun still stay in puzzle-solving, instead of telling what to do the players, I could hint at the potential of some objects and push the players to explore them.    
If I will continue working on the prototype, I would change the following:
1. Add a portal to go the underground that is unlocked by the key instead of just making the ground disappear, as some players are hesitant to go down once the ground disappeared.
2. Make the conversation with the NPC more interesting, maybe there could be a storyline and talking with the NPC will reveal some aspects of the story.
3. Make the level more difficult, mainly in the underground. Players should have quest(s) to do in the underground, instead of only needing to leave it.


# Iteration 2: Background story concept: dream world
## Design hypothesis
Will adding a storyline to the game, and having NPCs be the characters of this story motivate the players to pay more importance to the dialogues with the NPCs? 
> Background story: player is a psychology doctor invited by a mysterious association to enter the dream of a patient in coma. Player's goal is to find the patient in this dream world, to do so, they will have to collect keys to unlock different spaces. The NPC is the assistant from this association that will stay with the player and explain the general guidelines of the dream world to the player.
> In order to illustrate the concept of the dream world, the aesthetic of the world has been worked on the have a cartoon-like shaidng with outlines and vibrant colours.


## Questions for playtest:
1. How do you find the interaction with the Npcs?
2. Is there any point in the game that confuses you?
3. Are you actively searching for an NPC when you feel blocked?
4. How do you find the general aesthethics?


## Notes from playtest:
**Sara:** Talked with the NPC, however, decided to move to other places before the conversation has finished, discovered that the player cannot do so as long as they are still talking to the NPC. Understood there is an underground level to the game by looking at the floor’s graphics. Could not figure out how to use the mental energy points as she didn’t read the dialogue that contains the directive. After the first round, responded that the directives could stay on the dialogues, but could add a speech symbol next to the NPC to indicate a conversation is happening.
> Response to questions:
Suggested to make it obvious that the player has to finish the dialogue before moving the character. Is not instinctive to read the dialogue. Suggested setting a timer to the flying mode, so that player can only fly for a certain period of time.
 
**Sami:** Spotted a camera bug (object between player and camera when dialogue is prompted). Read carefully the dialogues, but still did not get the correlation between mental energy because did not see the UI indication at the top containing the number of mental energy collected. After talking to the NPC again, decided to run around to see what can be collected, found the key and went to the portal to go to the underground. Talked with NPC again from the underground, and unlocked the flying mode. Did not have time to finish the game.
> Response to questions:
Likes the visual aesthetics, thinks it goes very well with the dream concept. Suggested that the UI can be clearer to spot.

**Lucien:** Started with the dialogue, finds the concept interesting. Find the lilyblossoms and the key. Then tried walking on the portal and went to the underground. Found a bug (when player goes to the underground, and goes back to the top, mesh collider doesn't disable again). 
> Response to questions:
Suggested to add more nuance/mystery with the dialogues, as it will allow the player to be more curious and find the answers by exploring. Thinks that more correlation is needed between the key and portal, there could be an animation, or the portal can have some features of the key.

**Alex:** Reads the dialogue and found that collecting flowers will give mental energy, which will create lilypads. Ran out of lily blossom while trying to reach the higher lilypads, so went to the lower lilypad to get the key. Went to the underground after getting the key through the portal, talked with the NPC again, and tried searching for the second key to unlock new world, successfully found the second key and finished the game.
> Response to questions:
Enjoyed the aesthetics, and suggested that the conversation can play only once and not be able to be triggered again later. Likes the dream world concept, and the character of the NPC. Finds the player's avatar a bit creepy.

**Felicia:** Collected lilyblossoms, did not seem to want to use them to create objects. Colours and outlines give the feeling that you are in a dream. Thinks it is important to have the dialogue unlock with a button. 
> Response to questions:
Thinks player should not have to use all their mental energy level to fly, because feels like the effort of collecting items are wasted. Felt it was a little bit weird that the portal unlocks but no animation is displayed when it happens.

**Max:** Talked to the NPC, and went searching for lilypads, then found the key and hang around for sometimes searching for the use of the key. Decided to go to the portal again just to try out, and went to the underground. Flew to the top and was able to glitch through the ground collider to go to the upper world...From the upper world, takes time to have fun going from one place to another.
> Response to questions:
Thinks the plot is fun, and the general aesthetics works well with the plot.

**Paola:** Collected the flowers, created lilypads with the mental energy points, and went to the underworld. From the underworld, was able to find the flying mode after talking again with the NPC. 
> Response to questions:
Thinks the mirror world (underground) works well. Would be beneficial to make the floor mirror-like, so that it gives the hint that the downward world is a mirrored world. Likes the new graphics and the visual style.

**Owen:** First time playing: tried to climb on the lilypads. Noticed that some are too high to reach, then decided to explore around and found the lilyblossom, then was able to create some lilypads, but was still not able to reach the top. Explored more and found the key, went to the underground and talked to the NPC again.
> Response to questions:
Find that there is a lot of texts and did not take them all in. Wandered a bit to find the lilyblossom. Finds it hard to know where the lilypad gets created exactly, suggested that there could be an UI element indicating the center of creation.

## Reflection on the result of playtest:
Overall, most comments are revolving around the aesthetics of the world, saying that it illustrated the story well. There were almost no negative comment about the plot, except the comment from Owen that there is too much text from the NPC, which are hard to take in on the first time. I think I can simplify the length of the conversation, and leave the conversation more nuanced, so that I can leave some room for the player to find some pieces of the story through their own exploration and deduction. I observed that most players are able to complete the game within the 7 minutes of the playtest, so I believe I should increase the length of the game, either with a bigger map or with higher difficulty.

I also believe that I should work on more animations for the interactive elements, as this has been mentioned several times throughout the playtest, so that it could have to role of hinting at the player that something happened. Having more visual cues could also leverage the amount of texts.

## What did you learn? If you were to continue working on the prototype, what changes would you make?
I learnt that having plots did keep the players more interested through the conversation, and they catch the commands/navigation mechanisms quicker, however, the texts in dialogues should not contain too much information at once, and it would be useful to progressively increase the difficulty of the game, by starting the player with an easier environment to navigate.    
If I will continue working on the prototype, I would change the following:
1. Add animations when collecting the items.
2. Add new worlds with difficulty difference: such as a starter world, a medium world, and an expert world.
3. Adjust the flying mode, so that player will not have to use all their mental energy to fly in the underground level.


# Iteration 3: World levels and UI
## Design hypothesis
As I observed with Owen from the last playtest, new players to this game expressed some degree of difficulty in finding and interacting with game objects while old players have a fluid flow when playing the game. With this prototype, I would like to evaluate if integrating game objects one by one (separating the dream world into levels) will provide better guidance to the player while still conserving the open-world quality. 
> In order to test my hypothesis, I implemented the world layer concept where at first, only the assistant can be interacted with. Once the dialogue is completed, other interactive elements of the world are shown (such as the flowers and the stepper platforms). To help leverage the amount of conversation with the NPCs, a player's profile (with lifebar and collection count) is added, which gives a clue about the difference between flowers (mental energy) and red rocks (keys).


## Questions for playtest:
1. What do the environmental changes created by unlocking a new world layer makes you feel?
2. How hard do you find the game?
3. Is the UI understandable?
4. Any other recommendations?


## Notes from playtest:
**Owen:** Layer 0: looked attentively at the instructions. On layer 1, was able to go to the key after a few tries. Liked the energy bar at the top. Loved the character control. Likes the background, thinks it goes well with the dream concept. On layer 2, expressed that the flying experience is really enjoyable, suggested to have the flying mode consuming some mental power. Expressed that the collectibles' amount could increase, so that the mental energy could grow faster.
> Response to questions:
Thinks the Npc helps, but also because he played a lot of platformers so it is intuitive to collect items and find a direction.
 
**Sarah:** Layer 0: proceeded through the conversation. Layer 1: collected flowers. Intuitively (fluidly) jumps and creates objects to reach the top key. Layer 2: went down to the underground, talked again with the NPCs, proceeded to fly around and found the second key.
> Response to questions:
Positive comments about the environmental changes, thinks it adds to the concept of dream.

**Paola:** Layer 0: proceeded to read the conversation attentively again. On layer 1, commented that she likes the shadows in the sky. Thinks the player should start at the red center (the portal to the underground), as it is the nearest visual cue to the spawn point. On layer 2, was able to collect the other key.
> Response to questions:
Thinks environmental changes indicate different levels in the game and sets off a smooth introduction of the dream concept.

**Alex:** Liked the graphic. First time playing. On layer 0, intuitively mouseclicked to see messages. Likes the story. Reached the underground and got the second key. Likes the toon-style shade, and the player's control. Commented that one thing that could be improved is to fix the camera zoom when player collides accidentally to an object. 
> Response to questions:
Likes the graphics of the new layers of the world. 

**Max:** Layer 0: thinks the character looks like dofus* (?) Likes the small bites of text instead of the big chunks of texts. On layer 1, realized the red flower was for opening the gate to the underground. On layer 2, appreciated the flying mechanism because it allows the player to float around and get the flowers super fast (as compared to running). 
> Response to questions:
Suggested having more evident visual cue as of which object is the key and which one is for mental energy. Suggested that the portal could have a sign on it that indicates which object will unlock the gate.

**Falé** First time playing. Layer 0: passed through the dialogue pretty quick. Layer 1: learned how to create steppers by running around the flowers while pressing on the F key. Tried to jump on the stepper but could not reach the next stepper. Wandered around for a while to figure out that creating steppers will allow players to reach places impossible to reach otherwise. Did not find the key and did not unlocked layer 2.
> Response to questions:
Thinks the changing environment feels like the dream where time and space are undefined. The view changes add a wanky quality to the scene, which is good as it illustrates the bizarre side of dreams. Suggested to increase the increment on the UI (for mental power), so less flowers will be needed to fill the bar, giving a better sense of reward.


## Reflection on the result of playtest:
Overall, the implementation of the levels (dream layers) did not help the players enormously in their platforming experience, but it helped to further elaborate to concept of the game (dream world). The players who excelled in the platforming part still excelled, and the players who have trouble connecting the creation of steppers with bridging a way to the platforms still experienced difficulty with the platforming experience. However, on this version, all players were able to at least reach two platforms by creating steppers. Due to the levels, all players were able to communicate with the assistant before going to the platforms, so no one had trouble understanding the use of flowers. Although they were forced to follow the steps of talking to the assistant >> explore the world, their interest side also vary a lot and had taken different paths/methods to reach the goal.

With the new UI, almost all players were able to find the mental power level, and thus understand that if nothing appears when pressing F, it is because the player run out of mental power (compared to previous UI, often ignored by most of the players). In summary, even though adding levels did not make the game easier, it did have a very positive impact on storytelling and solidifying the game's concept.

## What did you learn? If you were to continue working on the prototype, what changes would you make?
I learnt that there are various ways to express the concept of the game, not everything related to the concept needs to be express by text or image, it can be shown through phenomenons, interaction and action-consequence correlation. For my game in particular, since it is not totally a dialogue-based game, having other elements that leverage the storytelling aspect in sequential order can be helpful to entertain players and keep their interest.   
For the final game, I would change the following:
1. Clean up the UI.
2. Replace the placeholder models of lilypads with actual models. Replace player's model if there is time.
3. Add an ending to the game.
4. Refine the dialogues of the NPC and assistant.
5. Hide the key in a less obvious place, so players can take their time to explore the entire environment.


# Final Game: Farewell Erren
## Implementations 
1. Proper UI, title page, and ending.
2. Proper assets, all modeled by myself except the player's model.
3. Flowers going on the skeleton tree each time a flower on the ground has been collected (hinting at the relationship of the player with the host >> the more mental energy the player gains, the more lively the central tree becomes).
4. Portal with a key carving on it (to hint at the relationship with the key).
5. Refined the dialogues with the NPCs.
6. Fixed bugs related to camera, scene transitions, and flying glitches.