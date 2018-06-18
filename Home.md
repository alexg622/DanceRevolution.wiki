# DanceRevolution

# Background and Overview 

DanceRevolution is a game where users will use the up, down, left, and right arrows to follow a pattern of steps that go to the beat of the music. 

# Functionality & MVP 

In DanceRevolution, users will be able to: 
- [ ] choose a difficulty setting 
- [ ] choose a song to play to
- [ ] mute the music 
- [ ] pause or start a game 
- [ ] follow a pattern of steps to the music with the arrow keys 

# Wireframes 

DanceRevolution will be an app where the user can mute the music by clicking the button on the top left of the screen.

Users will have their score and combos displayed at the top right of the screen. 

there will be an up, down, left, and right arrow at the bottom of the screen in the middle of the page. Arrows will fall down onto the dance pad and users will have to press the corresponding button to the arrow at the right time to receive a point. 

Users will be able to select a song and difficulty level.  

![](https://github.com/alexg622/DanceRevolution/blob/master/DanceRevoultion2.png?raw=true)

![](https://github.com/alexg622/DanceRevolution/blob/master/DanceRevolution1.png?raw=true)

# Architecture and Technologies 

DanceRevolution will use the following technologies: 

- Vanilla Javascript for structure and game logic 
- `HTML5 Canvas` for creation of arrow keys and a background canvas 

`arrows.js`: will handle holding the arrows for the game and dispensing them at the proper times
`game.js`: will handle the game logic and keep track of a players combos and points

# Implementation Timeline

## Day 1:

- [ ] Set up canvas, and arrows dimensions 
- [ ] Set up users arrows pad at the bottom of the screen 
- [ ] Research how to get the arrows to fall into the users arrows pad from the top of the screen 

## Day 2: 
- [ ] Complete the functionality of music for the app 
- [ ] Implement the functionality of the mute button 

## Day 3: 
- [ ] Complete functionality of allowing users to interact with the falling arrows, gaining points when hitting their arrow in sync with a falling one. 
- [ ] Complete functionality of a users score and combos appearing on the right of the screen. 

## day 4: 
- [ ] Complete three songs 
- [ ] Add medium difficulty for each song 

## Day 5: 
- [ ] Add hard difficulty for each song 
- [ ] Allow user to pause the game 

# Bonus Features 
- [ ] Pop up modal for a user to choose a difficulty 
- [ ] 6 different songs and to choose from 