Used in lexical analysis, this alphabet is inspired in script languages like python, ruby and coffeescript.

## Simple Structures

### Types
* Number
* String

### Operators
* Add
* Subtract
* Multiply
* Divide
* Exponential

### Control statements
* if - conditional control
* else - conditional control
* for - looping

### Functions
* draw - command to draw a object

### Objects
* Circle
* Arc
* Line
* Rectangle
* Elipse

## Sample code

Draws a simple circle in coordinate (100, 100)

``` ruby
circle = Circle.new
circle.position(100, 100)
circle.background('red') # hexa or by name
circle.lineWidth(2) # in pixels
```

Result
``` javascript
ctx.beginPath();
ctx.arc(100, 100, 50, 0, 2 * Math.PI, false);
ctx.fillStyle = "red";
ctx.fill();
ctx.lineWidth = 2;
ctx.stroke();
```


Draws a simple triangle with rects of one canvas element
``` ruby
   x = 100
   y = 10
   l = 100

   line1 = Line(x, y, x + l, y + l)
   line1.color('red')

   line2 = Line(x + l, y + l, x - l, y + l)
   line2.color('green')

   line3 = Line(x - l, y + l, x, y)
   line3.color('blue')
```
Result

``` javascript
  var x=100;
  var y=10;
  var l=100;
  ctx.beginPath();
  ctx.moveTo(x, y);
  ctx.strokeStyle = "red";
  ctx.lineTo(x + l, y + l);
  ctx.stroke();
  ctx.beginPath();
  ctx.moveTo(x + l, y + l);
  ctx.strokeStyle = "green";
  ctx.lineTo(x - l, y + l);
  ctx.stroke();
  ctx.beginPath();
  ctx.moveTo(x - l, y + l);
  ctx.strokeStyle = "blue";
  ctx.lineTo(x, y);
  ctx.stroke();

```
 A simple for

``` ruby
  circle = Circle.new
  circle.x = 100
  circle.y = 100
  circle.radius = 50

  for x in range(0, 5)
    circle.x = 100+(x*10)
    draw(circle)
  end
```
