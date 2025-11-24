# Project-for-verifying-completed-and-incomplete-tasks.py
This is a preliminary draft for a project to verify completed and incomplete tasks.py

# Task Verifying Project
This project helps you check which tasks you have completed and which you haven't.

## How to use
- Enter your tasks separated by commas.
- For each task, answer YES or NO.
- The program will classify tasks into completed and not completed.

.
.
tasks = input("Enter your tasks for today separated by comma: ").split(", ")
# Creat lists
done_tasks = []
not_done_tasks = []
#Loop through tasks and input verifiction
for task in tasks:
  print(f"\n{task}\n")
  done = input(f"Did you complete {task}")
  if done == "Yes":
    done_tasks.append(task)
    print("Great job!")
  elif done == "No":
    not_done_tasks.append(task)
    print("Try not put it off!")
  else:
    print("Invalid input")
    print("Please enter (YES/NO).")
# Display completed and uncompleted tasks
see = input("Would you like to see your tasks finished and not finished? (y/n):").upper()
if see == "YES":
  print(" ******** Done tasks ********")
  print(done_tasks)
  print()
  print(" ******** Not done tasks ********")
  print(not_done_tasks)
  print("press enter to exit......")
elif see == "NO":
  print("Press enter to exit......")
else:
  print("Invalid input!")
  print("write (YES/NO)")
