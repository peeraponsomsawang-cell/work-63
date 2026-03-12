n = int(input())

numbers = []
negative_count = 0

for i in range(n):
    num = int(input())
    numbers.append(num)
    
    if num < 0:
        negative_count += 1

difference = max(numbers) - min(numbers)

print(difference)
print(negative_count)
