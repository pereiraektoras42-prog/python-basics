# Create & Open file in write mode

file = open("example.txt", "w")

# Write to the file

file.write("Hello, Manuel\n")
file.write("This is a sample file\n")
file.write("how r u")

# Close the file

file.close()

# Open file in read mode

file = open("example.txt", "r")

# Read the entire content of the file

content = file.read()
print("File Content:\n" + content)
file.close()

# Appending to a File

file = open("example.txt", "a")
file.write("\nThis line was appended!")
file.close()

file = open("example.txt", "r")

# Read the entire content of the file

content = file.read()
print("File Content:\n" + content)
file.close()oons) 
            print("Result: {result} teaspoons")    
