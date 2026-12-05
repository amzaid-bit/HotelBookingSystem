# Hotel Booking System

## Summary
I made this project as a final project for a former course, Advanced Computer Science. We were allowed to choose what we would like to develop, and I chose to make a hotel booking system. This project allows a user to book a room at a (make believe) hotel. The user is asked for their name, phone number, age, and how long they'd like to stay. I use multiple files, along with structs and arrays to hold the information from the files, to act as a rudimentary database. After getting the user's information, I store the data into updated files.

## How it works

[Here is a video explanation of the program.](https://drive.google.com/file/d/1Ab34imQApyjoyfpniTPNXSTqTq6iEYs-/view?usp=sharing)

### "Database" setup
Arrays are declared corresponding to room types, and associated files are opened.

<img width="400" height="266" alt="HBS Rooms 1" src="https://github.com/user-attachments/assets/fe3398dc-ec79-4cc6-ac0c-fab5b78ce770" />

The arrays are filled with the contents from the file.

<img width="400" height="84" alt="HBS Rooms 2" src="https://github.com/user-attachments/assets/ffa981a7-4a3e-4198-b046-2a73b748e987" />

fillArray is a helper function that puts the information into the associated arrays.

<img width="400" height="129" alt="HBS Rooms 3" src="https://github.com/user-attachments/assets/32a8783a-668d-41c1-8236-8103653ee54a" />

### User input

[Here is a demonstration of the user input.](https://drive.google.com/file/d/1RnI8vQq5GyOvsiusNTar-PA4e59OPhKy/view?usp=sharing)

The user is prompted for which room they would like to book, their name, contact information, and age. The program verifies room availability and calculates pricing. A receipt is output for the user, and their information is stored in an updated file.

## Reflection
When I originally built this project, I did not know about databases such as SQL. The program utilizes a rudimentary database made up of multiple text files, structs, and arrays to organize the information. I plan to revisit the project, and implement a proper database. This would vastly improve the project, simplifying much of the logic and operations.
