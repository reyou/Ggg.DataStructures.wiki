### Word Ladder

![](https://i.imgur.com/79yu4kB.png)
![](https://i.imgur.com/LW3scZo.png)
![](https://i.imgur.com/6wOxEIU.png)

***

### Perfect Squares

![](https://i.imgur.com/rUuYXVJ.png)

```
var numSquares = function(n) {
    let db = [];
  for (let i = 0; i < n + 1; i++) {
    db[i] = 99999;
  }
  db[0] = 0;
  db[1] = 1;
  for (let i = 0; i <= n; i++) {
    for (let j = 0; j * j <= i; j++) {
      db[i] = Math.min(db[i], db[i - j * j] + 1);
    }
  }
  return db[n];
    
};
```

### Open the Lock

![](https://i.imgur.com/quI1y1O.png)

```
function isDeadEnd(deadends, item) {
  for (let i = 0; i < deadends.length; i++) {
    if (deadends[i] === item) {
      return true;
    }
  }
  return false;
}
function getArrString(arr) {
  let builder = "";
  for (let i = 0; i < arr.length; i++) {
    builder += arr[i];
  }
  return builder;
}
var openLock = function(deadends, target) {
  let queue = [];
  let visited = [];
  queue.push("0000");
  let path = 0;
  while (queue.length > 0) {
    let children = [];
    while (queue.length > 0) {
      let item = queue.shift();
      children.push(item);
    }
    for (let k = 0; k < children.length; k++) {
      let item = children[k];
      if (item === target) {
        return path;
      }
      if (isDeadEnd(deadends, item)) {
        continue;
      }
      for (let i = 0; i < item.length; i++) {
        let itemArr = item.split("");
        let up = parseInt(itemArr[i]) + 1;
        let down = parseInt(itemArr[i]) - 1;
        if (up > 9) up = 0;
        if (down < 0) down = 9;
        itemArr[i] = up;
        var itemString = getArrString(itemArr);
        if (!visited[itemString]) {
          visited[itemString] = 1;
          queue.push(itemString);
        }
        itemArr[i] = down;
        itemString = getArrString(itemArr);
        if (!visited[itemString]) {
          visited[itemString] = 1;
          queue.push(itemString);
        }
      }
    }
    path++;
  }
  return -1;
};
```


### Number of Islands

![](https://i.imgur.com/ZuDxijw.png)

```
/**
 * @param {character[][]} grid
 * @return {number}
 */
var numIslands = function(grid) {
    let result = 0;
    for (let i = 0; i < grid.length; i++) {
        for (let j = 0; j < grid[0].length; j++) {
            result += explore(i, j, grid);
        }
    }
    return result;
};

function explore(row, col, grid) {
    if (row >= grid.length) {
        return 0;
    }
    if (col >= grid[0].length) {
        return 0;
    }
    if (col < 0) {
        return 0;
    }
    if (row < 0) {
        return 0;
    }
    let cell = grid[row][col];
    if (cell == 1) {
        grid[row][col] = -1;
    } else if (cell == 0) {
        return 0;
    } else if (cell == -1) {
        return 0;
    }
    // right   
    explore(row, col + 1, grid)
    // bottom
    explore(row + 1, col, grid);
    // left
    explore(row, col - 1, grid);
    // top
    explore(row - 1, col, grid);

    return 1;
}
```

### Walls and Gates

![](https://i.imgur.com/BogF7k2.png)

```
/**
 * @param {number[][]} rooms
 * @return {void} Do not return anything, modify rooms in-place instead.
 */
const INF = 2147483647;
var wallsAndGates = function(rooms) {
    let gates = [];
    for (let row = 0; row < rooms.length; row++) {
        for (let col = 0; col < rooms[0].length; col++) {
            if (rooms[row][col] === 0) {
                gates.push({
                    row: row,
                    col: col
                })
            }
        }
    }    
    resolve(rooms, gates);
}

function resolve(rooms, gates) {
    while (gates.length > 0) {
        let gate = gates.pop();       
        let row = gate.row;
        let col = gate.col;

        // go up
        if (row > 0 && rooms[row - 1][col] > 0) {
            if (rooms[row][col] + 1 < rooms[row - 1][col]) {
                rooms[row - 1][col] = rooms[row][col] + 1;
                gates.push({
                    row: row - 1,
                    col: col
                });
            }
        }

        // go down
        if (row < rooms.length - 1 && rooms[row + 1][col] > 0) {
            if (rooms[row][col] + 1 < rooms[row + 1][col]) {
                rooms[row + 1][col] = rooms[row][col] + 1;
                gates.push({
                    row: row + 1,
                    col: col
                });
            }
        }

        // go left
        if (col > 0 && rooms[row][col - 1] > 0) {
            if (rooms[row][col] + 1 < rooms[row][col - 1]) {
                rooms[row][col - 1] = rooms[row][col] + 1;
                gates.push({
                    row: row,
                    col: col - 1
                });
            }

        }

        // go right
        if (col < rooms[0].length - 1 && rooms[row][col + 1] > 0) {
            if (rooms[row][col] + 1 < rooms[row][col + 1]) {
                rooms[row][col + 1] = rooms[row][col] + 1;
                gates.push({
                    row: row,
                    col: col + 1
                });
            }
        }

    }
}
```