# number-guessing-game
number-guessing-game
import random

number = random.randint(1, 100)
guess = None

print("I'm thinking of a number between 1 and 100!")

while guess != number:
    guess = int(input("Take a guess: "))
    
    if guess < number:
        print("Too low! Try again.")
    elif guess > number:
        print("Too high! Try again.")
    else:
        print("You got it! 🎉")
