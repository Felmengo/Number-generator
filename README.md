# Number-generator
It generates numbers that you select, and the program stops from the number that you can select, from the point where it was randomly generated.   It also shows you in which run your number appeared.
# Code
```
import random
import time

number_passes = 0 # number of passes

print("(--Number generator--)")
print("Thank you very much for using this program :)")

your_min_number = int(input("choose the minimum of the randomly generated number:")) # Determine the value of the minimum number
time.sleep(.1)
your_max_number = int(input("choose the maximum of the randomly generated number:")) # Determine the value of the maximum number
if your_max_number < your_min_number or your_max_number == your_min_number: # Is your maximum number greater than your minimum number or the same??
    print("Error!, your maximum number should be greater than your minimum number! restart the program, tip: use the up arrow key and tap enter for a quick restart'") # Error message
else: # otherwise the program continues
    time.sleep(.1)
    your_number = int(input("at which number should you stop?:")) # Determine which number to stop at!
    if your_number > your_max_number or your_number < your_min_number: # Is the number you are looking for smaller than your maximum number?
        print("Error!, your number should be less than or equal to your maximum number but greater than your minimum number! restart the program, tip: use the up arrow key and tap enter for a quick restart'") # Error message
    else:   # otherwise the program continues

        while True:  # repeats the code in the loop
            random_number = random.randint((your_min_number), (your_max_number)) # certain_number is the current one generated random.radiant
            print(f"Generated number: {random_number}") 
            number_passes += 1 # number of passes added
            time.sleep(.1) # Delay per run for performance
            if random_number == your_number: # if random_number is equal to your number
                print(f"{random_number}, number of passes: {number_passes}") # Shows your number and the process until your number is generated 
                break # Loop is aborted
