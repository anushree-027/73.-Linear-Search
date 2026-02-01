# 73.-Linear-Search
numbers = [4, 2, 7, 1, 8, 3, 6]
x = int(input("Enter the number to be found: "))
found = False

for i in range(len(numbers)):
    if numbers[i] == x:
        print("Search successful, element found at position", i)
        found = True
        break

if not found:
    print("Oops! Search unsuccessful")
