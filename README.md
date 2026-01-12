# python-digit-sum-single-digit

# Python program to calculate sum of digits until it reduces to a single digit

# Reading number
number = int(input("Enter number: "))

total_sum = 0
step = 1

condition = True

while condition:
    # Sum the digits of the current number
    while number:
        total_sum += number % 10
        number //= 10

    print("Step-%d Sum: %d" % (step, total_sum))
    
    # Prepare for next iteration
    number = total_sum
    total_sum = 0
    step += 1
    condition = number > 9  # Continue until number is single digit


OUTPUT:

Enter number: 99999999999
Step-1 Sum: 99
Step-2 Sum: 18
Step-3 Sum: 9
