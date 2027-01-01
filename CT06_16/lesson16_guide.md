# Lesson 16 - Turtle Graphics Advanced Projects

**To see your turtle:**
1. Click Run once. The terminal will look stuck. That is normal.
2. Open the "Ports" tab (next to "Terminal").
3. Click the globe icon on "Turtle window (open this one)", port 6080.

Keep the turtle tab open. You can use it every time you run your code.

**To run your code again:**
1. Click the X on the turtle window to close it.
2. Click Run. Then go back to the turtle tab.

If the program does not stop, click the bin icon on the terminal.

----------------------------------------------------------------------

## Task 1: Nested Loops

**Task 1a**:
Draw a square using a 'for' loop.

1. Import the 'turtle' library
2. Create a turtle called 't' using 'turtle.Turtle()'
3. Using a 'for' loop, draw a square:
        Number of sides: 4
        Turn: 90 degrees to the right
        Length: 100
4. End off with 'turtle.done()' to keep the window open

**Task 1b**:
Modify your code from Task 1a to draw 3 squares in a row.

1. Add a new 'for' loop above your square loop. It repeats 3 times.
2. Move your square loop inside the new loop (select it, then press
   Tab)
3. After each square, move forward 100

----------------------------------------------------------------------

## Task 2: Spirographs

A spirograph is one shape drawn again and again, turned a little
each time.

**Task 2a**:
Modify your code from Task 1b to draw a spirograph.

1. Change the outer loop to repeat 36 times
2. Remove the line that moves forward after each square. Turn right
   by 10 degrees there instead.
3. Use '.speed()' to draw faster
4. Use '.color()' to change the colour

**Task 2b**:
Change the inner loop to make a spirograph from each of these shapes:

1. Triangle: 3 sides, turn 120
2. Hexagon: 6 sides, turn 60
3. Octagon: 8 sides, turn 45
4. Star: 5 points, turn 144

----------------------------------------------------------------------

## Task 3: Rainbow Spiral

Draw a spiral that grows and changes colour.

1. Import the 'turtle' library, and create a turtle called 't'
2. Make the turtle draw fast
3. Create a list of colours
4. Create a variable called 'length' and assign '3' to it
5. Using a 'for' loop, repeat 20 times
6. Inside it, use a second 'for' loop to go through every colour in
   the list:
        a. Set the turtle to that colour
        b. Move forward by 'length'
        c. Turn right by 91 degrees
        d. Add 3 to 'length'
7. End off with 'turtle.done()'

**Bonus**
Turn a little more than 72 degrees, or a little more than 144
degrees, to make other spirals.

----------------------------------------------------------------------

## Task 4: Pizza Generator

Create a program that asks the user for pizza toppings, draws a
pizza, and places the toppings on it.

**Task 4a**: Toppings list

1. Print a welcome message
2. Create an empty list called 'toppings'
3. Using a 'while' loop, ask the user for a topping
4. Add each topping to the list, and print what was added
5. End the loop when the user types "cook"
6. Print the list

### Example:
    Topping? olive
    Added olive
    Topping? ham
    Added ham
    Topping? cook
    ['olive', 'ham']

**Task 4b**: Pizza base

Add to your code from Task 4a.

1. Import the 'turtle' and 'random' libraries
2. Create a turtle called 't'
3. Draw a filled "peru" circle with a radius of 200
4. Draw a filled "gold" circle with a radius of 180 on top of it
5. End off with 'turtle.done()'

Hint:
A circle starts drawing from its bottom. To put the middle of the
circle at (0, 0), lift the pen and go to the bottom of the circle
first.

You will require the following:
1. .penup() and .pendown()
2. .goto()
3. .color()
4. .begin_fill() and .end_fill()
5. .circle()

**Task 4c**: Place the toppings

Add to your code from Task 4b.

1. Remove 'turtle.done()' from the end of your code
2. Using a 'for' loop, go through the 'toppings' list
3. Inside it, use a second 'for' loop that repeats a random number of
   times, between 10 and 15:
        a. Create 'x' and 'y' variables. Assign each a random value
           between -130 and 130.
        b. Lift the pen, go to 'x' and 'y', then put the pen down
        c. Using 'if' and 'elif', draw a different shape for each
           topping. Design your own!
4. End off with 'turtle.done()'

Note:
The words in your 'if' conditions must match the toppings that the
user types.
