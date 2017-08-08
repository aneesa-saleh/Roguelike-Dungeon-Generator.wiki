# Roguelike Dungeon Generator
This project was made to generate dungeons for the Free Code Camp challenge, [Build a Roguelike Dungeon Crawler Game](https://www.freecodecamp.com/challenges/build-a-roguelike-dungeon-crawler-game). It generates a dungeon with rooms of random size (within a range) and random location, then connects the rooms with passages.

## Usage
Once **DungeonGenerator.js** is included in your project, a global object `Dungeon` will be available. It has a method `generator` that takes the dimensions of the dungeon, number of attempts to draw rooms and the minimum and maximum size of the rooms.

``` 
let DungeonGenerator = Dungeon.generator(size,attempts,minRoomSize,maxRoomSize),
	dungeon = DungeonGenerator.dungeon,
	room = DungeonGenerator.room;

```

Example of usage: https://codepen.io/aneesa_saleh/pen/KvaJKL

## Generator function
The `generator` function creates a 2-Dimensional array, randomly adds rooms and connects them with passages. It also generates an array containing the dimensions and positions of all rooms in the dungeon. This is to make it easier when adding items and enemies to the dungeon. They can be placed in a random room (or in each room randomly) rather than having to search through the whole dungeon array and validate whether each element of the array is part of a room.
#### Parameters
* int `size` - Dimensions of the square dungeon

	*Default: 50; Range: 25 - 250*

* int `attempts` - number of attempts to place rooms.

	*Default: 1000; Range: 50 - 2000*

* int `minRoomSize` - minimum width/height of rooms

	*Default: 6; Range: 4 - 20*

* int `maxRoomSize` - maximum width/height of rooms

	*Default: 12; Range: 4 - 20*

*Note: The width/height of rooms is randomly chosen from the range **minRoomSize** to **maxRoomSize** (inclusive).*

#### Return value
`{dungeon: {Object}[][], rooms: [{Object}]` - An object containing a `dungeon` object and `rooms` object.

`dungeon` -  2-D array of objects representing a dungeon with rooms and passages.
Possible values of each object:
* {type: 'wall'}
* {type: 'room'}
* {type: 'passage'}

`rooms` - An array of rooms showing dimensions and positions of each room in the dungeon. 

Sample object:
`{row: 10, col: 15, width: 5, height: 6}`


## Sample Dungeon

![Dungeon Sample](http://res.cloudinary.com/dureqwfrj/image/upload/v1502187199/dungeon_on6xgw.png)
