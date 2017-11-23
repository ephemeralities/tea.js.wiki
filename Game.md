# Introduction
The game is the brain and heart of everything. It contains all vital systems, and provides access to all features.

As of now, only one instance of a game can exist at a time. This may be changed in the future.

# Creating a new Game

When a new instance of a game is created, a canvas is automatically created and appended to the document body. 
```javascript
var game = new Game(width, height, anti-aliasing); //anti-aliasing defaults to false
```


# Basic Usage

```javascript
game.camera.x += 10;
```