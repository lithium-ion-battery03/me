import random
import time

c=input("are you 18+?(y/n): ")
if c=="y":
    print("ok, you can enter")
else:
    print("get over 18 first minichacho")
    exit()

    
p = input("enter what game you wanna play(rock paper  , word guess): ").strip().lower() 

if p == "rock paper": 
    print("ok running rock paper game")
    time.sleep(1)
    random_choices = ("rock", "paper", "scissor") 
    print("welcome to rock , paper , scissor game") 
    while True: 
        user_choice = input("enter rock , paper , scissor or quit: ").strip().lower() 
        if user_choice == "quit": 
            print("ok") 
            break 
        if user_choice not in random_choices: 
            print("invalid input") 
            continue 

        computer_choice = random.choice(random_choices) 
        print(f"computer choose: {computer_choice}") 
        if user_choice == computer_choice: 
            print("tie") 
        elif ((user_choice == "rock" and computer_choice == "scissor") or 
              (user_choice == "scissor" and computer_choice == "paper") or 
              (user_choice == "paper" and computer_choice == "rock")): 
            print("you won") 
        else: 
            print("computer won") 
            

else: 
    print("running word guessing game")
    time.sleep(1)
    random_words = ("apple", "blueberry", "banana", "tomato") 
    real_word = random.choice(random_words) 
    user_guess = ""
    attempts = 0 
    x = int(input("enter how many attempts you want: ")) 
    if int(x) > 10: 
        print("write below 10 smartass") 
        exit() 
    max_attempts = x 
    print("welcome to fruit guessing game") 
    time.sleep(1) 
    print(f"you have {max_attempts} attempts to guess word") 
    time.sleep(1) 
    print(f"hint: the word has {len(real_word)} letter") 
    print("generating hint for word") 
    time.sleep(2) 
    if real_word == "banana": 
        print("its a long yellow coloured fruit") 
    if real_word == "apple": 
        print("that fruit keeps docotor away") 
    if real_word == "blueberry": 
        print("small ahh blue fud") 
    if real_word == "tomato": 
        print("is a vegetable but  people thinks its fruit") 
        
    while user_guess != real_word and attempts < max_attempts: 
        user_guess = input("enter your guess: ").strip().lower() 
        attempts += 1 
        if user_guess == real_word: 
            print(f"congrats you guessed word in {attempts} attempt") 
            print("you won") 
            
            exit() 
        else: 
            print(f"you have {max_attempts-attempts} attempts left to guess") 
if max_attempts-attempts==0:
    print(f"the real word was {real_word} "
          "thanks for playing :)")
       
