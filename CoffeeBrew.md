The main class for coffeelite. Mainly used for drawing and displaying an image.

# Functions


## constructor
```typescript
constructor(width: number, height: number) {...}
// The main window/display.
```
Example: 
```javascript
let brew = new CoffeeBrew(320, 240);
// Creates window with dimensions 320x240px.


```
## fill
```typescript
fill(color: string) {...}
// Fills the screen with the specified color.
```
Example:
```javascript
brew.fill('purple');
// Fills the window with a purple color.
```


## line
```typescript
line(color: string, x1: number, y1: number, x2: number, y2: number, width?: number) {...}
// Draws a <color> line from (x1, y1) to (x2, y2) with a line thickness of <width> (optional, 1px by default).
```
Example:
```javascript
brew.line('blue', 0, 0, 50, 50);
// Draws a blue line from (0, 0) to (50, 50).
```


## rect
```typescript
rect(color: string, x: number, y: number, width: number, height: number) {...}
// Draws a <color> filled rectangle at (x, y) with dimensions of (width, height).
```
Example:
```javascript
brew.rect('blue', 0, 0, 50, 50);
// Draws a blue rectangle from (0, 0) with dimensions of 50x50px.
```