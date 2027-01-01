# Lesson 15 - Turtle Graphics

**To see your turtle:**
1. Click Run once. The terminal will look stuck. That is normal.
2. Open the "Ports" tab (next to "Terminal").
3. Click the globe icon on "Turtle window (open this one)", port 6080.

Keep the turtle tab open. You can use it every time you run your code.

**To run your code again:**
1. Click the X on the turtle window to close it.
2. Click Run. Then go back to the turtle tab.

If the program does not stop, click the bin icon on the terminal.

---------------------------------------------------------------------

# Task 1: Creating a window
**Task 1a**:
By importing the 'turtle' library and using the following functions,
create a blank window that stays:
1. turtle.Screen()
2. .mainloop()

**Task 1b**:
Modify your code to create a window that is 600 in width and 400 in
height

Hint:
???.setup(width=???, height=???)

---------------------------------------------------------------------

# Task 2: Creating a Turtle
By modifying the code you have done previously, create the
following turtles:

**Your new code must be between the turtle.Screen() and .mainloop()
lines**

**Task 2a**:
Create an orange turtle

1. Using 'import', import the 'turtle' library
2. Using the 'turtle.Turtle()' function, create a turtle called "t"
3. Using the '.shape()' function, set the shape of "t" to a turtle
4. Using the '.fillcolor()' function, turn "t" orange

**Task 2b**:
Create a green square

1. Using 'import', import the 'turtle' library
2. Using the 'turtle.Turtle()' function, create a turtle called "square"
3. Using the '.shape()' function, set the shape of "square" to a square
4. Using the '.fillcolor()' function, turn "square" green

---------------------------------------------------------------------

# Task 3: Drawing
Given the number of sides and the turn at each corner, draw each of the
following shapes using a loop and the following functions:
    .seth()
    .up()
    .down()
    .forward()
    .backward()
    .left()
    .right()

**Task 3a**: Draw a line
Number of sides: 1
Turn: none

**Task 3b**: Draw a triangle
Number of sides: 3
Turn: 120 degrees

**Task 3c**: Draw a square
Number of sides: 4
Turn: 90 degrees

**Task 3d**: Draw a pentagon
Number of sides: 5
Turn: 72 degrees

**Task 3e**: Draw a hexagon
Number of sides: 6
Turn: 60 degrees

**Task 3f**: Draw a circle
Number of sides: 360
Turn: 1 degree

---------------------------------------------------------------------

# Task 4: Creating a Crosshair (.goto(), .setx() and .sety())
Write a program that moves the turtle to draw a horizontal line
across the middle of the screen and then a vertical line down the
centre of the screen, creating a crosshair pattern.

1. Import the 'turtle' library
2. Using 'turtle.Screen()', create a turtle screen and set the window
   size to 600x400 using the following line of code:
        Hint: ???.setup(width=???, height=???)
3. Create a turtle, and use '.penup()'
4. Use '.goto()' to position your turtle at x = -300 and y = 0
5. Use '.pendown()' and use '.setx()' to set your turtle's x position
   to x = 300
6. '.penup()' and using '.goto()', reposition your turtle to
   x = 0 and y = 200
7. Use '.pendown()' and '.sety()' to set your turtle's y position
   to y = -200
8. End off with a '.mainloop()' function to keep the window open

---------------------------------------------------------------------

# Task 5: Random Points (.write())
Write a program where the turtle moves to 10 random positions on the
screen, drawing a small square at each spot. Display the x and y
coordinates of each position next to the squares.

1. Import 'turtle' and 'random' library
2. Create a 600x600 turtle screen using 'turtle.Screen()' and
   '.setup(width=,height=)' function
3. Within a 'for' loop,
        a. Create 'x' variable and assign a random value between
           -280 and 280.
        b. Create 'y' variable and assign a random value between
           -280 and 280.
        c. Using '.goto()', position your turtle at the random
           coordinate 'x' and 'y' generated.
        d. Using a 'for' loop and the movement commands, draw a 5x5
           small square
        e. Reposition your turtle object 40 steps lower than the
           randomly generated x and y coordinate
        f. Write the coordinate of the square using '.write()'

---------------------------------------------------------------------

# Task 6: Follow the Edge (algorithm to detect edge)
Using .xcor() and .ycor() to detect the edge, make the turtle move
around the perimeter of the screen, turning at the corners.

1. Import the 'turtle' library
2. Create a 400x400 screen using '.Screen()' and '.setup()'
3. Create 2 variables that holds the x and y limit
4. Using .goto(), position the turtle at the lower left corner of the
   limit
5. Within a forever loop, move the turtle along each of the 4 edges.
   Use the following format for each edge, and turn the turtle at each
   corner:
        While 'x' coordinate of turtle is less than 'x' limit,
             Move forward
        Turn left 90

Hint:
The window edge is 200 from the middle. Use a limit that is a little
smaller, such as 180. When the turtle moves left or down, its
coordinate gets smaller, so change your condition for those edges.

To stop the program, click the bin icon on the terminal.
