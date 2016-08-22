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
* if
* else
* while
* for
* function
* draw

## Sample code

Draws a simple circle in coordinate (100, 100) of one canvas element

```
draw circle(r) in (100, 100)
   background('red') # hexa or by name
   lineWidth(2) # in pixels
end
```

Draws a simple triangle with rects of one canvas element
```
# To be called any times
function doTriangle(x, y, l)
   moveTo(x, y) # init from this point

   lineWidth(2) # set line width in px

   draw rect(l, l)
      lineColor('blue') # set line color
   end

   draw rect(l/2, l/2)
      lineColor('red') # set line color
   end

   draw rect(x, y)
      lineColor('green') # set line color
   end
end
```