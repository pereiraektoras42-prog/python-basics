## Writing using 'with'
'''
"The statement ensures that
 files are properly closed
 even if an eror occurs"
'''

with open("data.txt","w") as file:
    file.write("Hello Manuel")

# appending to a file

with open("data.txt","a") as file:
    file.write("You are an IDIOT")

# Reafing using 'with' statment

with open("data.txt","r") as file:
    print(file.read())
file.close()oons) 
            print("Result: {result} teaspoons")    
