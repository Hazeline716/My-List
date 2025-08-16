# Create an empty list
my_list = []

# Append elements to my_list
my_list.append(10)
my_list.append(20)
my_list.append(30)
my_list.append(40)

# Insert the value 15 at the second position in the list
my_list.insert(1, 15)

# Extend my_list with another list
my_list.extend([50, 60, 70])

# Remove the last element from my_list
my_list.pop()

# Sort my_list in ascending order
my_list.sort()

# Find and print the index of the value 30 in my_list
index = my_list.index(30)
print("Index of 30:", index)

# Print the final list
print("Final List:", my_list)
Here's a step-by-step breakdown of the operations:

1. my_list is created as an empty list: []
2. Elements are appended: [10, 20, 30, 40]
3. 15 is inserted at the second position: [10, 15, 20, 30, 40]
4. my_list is extended with [50, 60, 70]: [10, 15, 20, 30, 40, 50, 60, 70]
5. The last element (70) is removed: [10, 15, 20, 30, 40, 50, 60]
6. my_list is sorted in ascending order (already sorted in this case): [10, 15, 20, 30, 40, 50, 60]
7. The index of 30 is found and printed: 3

The final output will be:
Index of 30: 3
Final List: [10, 15, 20, 30, 40, 50, 60]
