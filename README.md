# 39.insert-number
numbers = [3,4,1,9,6,2,8] 
print(numbers) 
x = int(input("Enter the number to be inserted: ")) 
y = int(input("Enter the position: ")) 
numbers.insert(y,x) 
print(numbers)
OUTPUT:
[3, 4, 1, 9, 6, 2, 8]
Enter the number to be inserted: 7
Enter the position: 5
[3, 4, 1, 9, 6, 7, 2, 8]
