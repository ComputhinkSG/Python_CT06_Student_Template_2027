# Lesson 14 - Advanced Projects with Lists

## Recap 1: Die Rolling Simulator
**Recap 1a**:
Create a program that simulates the rolling of a die 5 times by
storing each roll in a list.

At the end of the 5 rolls, print the list.

Example Output:
[4, 6, 5, 3, 4]

1. Import the 'random' library
2. Create an empty list called 'rolls'
3. Using a 'for' loop, and the 'random.randint()' function, append
   a random number generated into the list. Repeat 5 times.
4. Print the 'rolls' list.

**Recap 1b**:
Using a 'for' loop, expand on your answer in Recap 1a to add up all
the numbers in the list generated

Example Output:
[4, 6, 5, 3, 4]
Sum: 22

1. Create a variable 'total' with the value of 0
2. Using a 'for' loop, loop through the 'rolls' list:
        Add each item in the list into the variable 'total'
3. Print the sum of all values in the list using string concatenation.

---------------------------------------------------------------------

## Task 1: Printing Parallel Lists
Create 2 parallel lists with 4 values each:
1. 'fruits': a list of fruits
2. 'prices': a list of the prices of the fruits

Use a 'for' loop to print each fruit with its price in this format:

    Apple costs $2.

---------------------------------------------------------------------

## Task 2: Inventory Stock Checker
Create a program that checks a supermarket's stock levels and allows
the user to search for an item.

**Task 2a**:
Use these 2 lists:

items = ["Apple", "Milk", "Bread", "Egg", "Chocolate"]
stock = [15, 0, 8, 25, 3]

1. Using a 'for' loop, go through both lists to check the status of
   each item. If the stock is:
        Equal to 0, the status is "Out of Stock"
        Less than 10, the status is "Low Stock"
        10 or more, the status is "Well Stocked"
2. Print each result in this format:

    Item: Apple | Stock: 15 | Status: Well Stocked

**Task 2b**:
1. Ask the user to input an item to check
2. Check if the item is in the list
3. If the item is in the list, find its index and print the result in
   this format:

    Result: We have 15 Apple(s) remaining.

4. If the item is not in the list, print an error message:

    Error: Item not found in database.

---------------------------------------------------------------------

## Task 3: Bookshop Shopping List
Create a program that adds items to a shopping list, calculates their
costs and prints a receipt.

**Task 3a**:
Use this list:

shopping_list = ["Pens", "Pencils", "Erasers", "Notebooks"]

1. Print the current shopping list
2. Ask the user how many more items they want to buy
3. Using a 'for' loop, ask for each item and append it to the
   shopping list
4. Print the updated shopping list

**Task 3b**:
1. Create an empty list called 'price_list' to store the costs
2. For each item in the shopping list:
        a. Ask for the price
        b. Ask for the quantity
        c. Multiply the price and quantity, and append the answer to
           'price_list'
3. Print 'price_list'

**Task 3c**:
1. Using a 'for' loop, print the shopping list and price list in the
   format below
2. Add up the total cost and print it
3. Show all costs with 2 decimal places

Example Output:
    --- Shopping Complete! ---
    You bought: ['Pens', 'Pencils', 'Erasers', 'Notebooks']
    --- Order Summary ---
    Pens: $3.00
    Pencils: $5.00
    Erasers: $4.00
    Notebooks: $12.00
    --------------------
    Total Cost: $24.00

---------------------------------------------------------------------

## Task 4: Scissors Paper Stone
Create a Scissors Paper Stone game. The user plays against a computer
that picks randomly. The first player to 3 points wins.

**Task 4a**:
1. Print "--- Welcome to the Scissors Paper Stone Arena! ---"
2. Create a list of possible moves:
        ["scissors", "paper", "stone"]
3. Create 2 variables, 'player_score' and 'computer_score', and
   assign '0' to both
4. Using a 'while' loop, ask for the user's move while both
   'player_score' and 'computer_score' are less than 3

**Task 4b**:
Import the 'random' library at the top of your code.

In the 'while' loop:
1. Use 'random.choice()' to let the computer pick from the list of
   moves, and print its move
2. Compare the user's move and the computer's move to find out who
   won the round
3. Add 1 to 'player_score' or 'computer_score' depending on the
   result. If it is a tie, do not add to either score.
4. Print the result and the scores

Example Output:
    Pick scissors, paper, or stone: stone
    Computer chose: scissors
    You win this round!
    Score - You: 1 | Computer: 0

**Task 4c**:
1. After the 'while' loop has ended, print "--- FINAL RESULT ---",
   then print who won:
        "You have defeated the computer!"
        "The computer has won the game."
2. Modify the loop to check for invalid choices. If the user's move is
   not in the list, print "Invalid choice, try again!" and ask again.
   Do not count it as a round.
