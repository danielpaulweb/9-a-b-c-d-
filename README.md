# 9-a-b-c-d-
students = [
    (101, "Arun", 85),
    (102, "Ravi", 90),
    (103, "Kiran", 78),
    (104, "Raja", 88),
    (105, "Ajay", 92)
]

print("Roll no\t Name\t Marks")
for student in students:
    roll, name, marks = student
    print(roll, "\t", name, "\t", marks)

9(b)


A = {10, 20, 30, 40, 50}
B = {30, 40, 50, 60, 70}

print("Union:", A | B)
print("Intersection:", A & B)
print("Difference A-B:", A - B)
print("Difference B-A:", B - A)
print("Symmetric Difference:", A ^ B)

print("30 in A:", 30 in A)
print("80 not in A:", 80 not in A)

9(c)

A = {"Arun","Ravi","Kiran","Rahul"}
B = {"Arun","Ravi","Ajay","Kiran"}
C = {"Arun","Ravi","Kiran","Vijay"}
all_students = {"Arun","Ravi","Kiran","Rahul","Ajay","Vijay","sita"}
passed_all = A & B & C
failed_one = all_students-passed_all
passed_two =((A & B)- C) |((B  & C)- A) | ((A & C)- B)
print ("passed all three subjects:",passed_all)
print ("failed atleast one subject:",failed_one)
print ("passed exactly two subjects:", passed_two)

9(d)

days = frozenset(["Monday", "Tuesday", "Wednesday"])
print("Frozenset:", days)

# Demonstrating immutability
try:
    days.add("Thursday")
except AttributeError:
    print("Frozenset cannot be modified")

# Using frozenset as dictionary key
Student = {
    days: "Working Days"
}
print("Dictionary:", Student)

# Mutable elements are not allowed
try:
    x = frozenset([[1, 2], [3, 4]])
except TypeError:
    print("Frozenset cannot contain mutable elements like lists")
    
