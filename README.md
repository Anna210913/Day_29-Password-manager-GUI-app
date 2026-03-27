# Day_29-Password-manager-GUI-app
A simplified version of tools like google password manager but built using Python's tkinter.

The project allows users to generate strong, randomly generated passwords, save login details (i.e., website, email, password), and retrieve saved credentials when needed.

## How the code works:
- A user-friendly interface is created using tkinter, with structured layout        using grid() and columnspan
- A canvas widget is used to display a logo image at the top of the app
- Users input:
    Website
    Email/Username
    Password
- The app includes a password generator that creates a strong password using random   letters, numbers, and symbols
- Automatically copies it to the clipboard using pyperclip
- The data (emails, websites, & passwords) are stored in a JSON file
- Existing data can be read, updated, and rewritten
- A search feature allows users to:
    Retrieve saved credentials for a specific website
    Display results using pop-up dialog boxes
- The app uses message boxes to alert users when fields are empty, show errors     (e.g., file not found) and display retrieved login details


## What I learned:
- Advanced Tkinter UI design
- Using Canvas to display images
- Structuring layouts with grid() and columnspan
- Improving user experience with spacing and alignment
- Working with interactive components i.e., Buttons, entry fields, and labels
- Triggering functions through button clicks i.e., Dialog boxes and pop-ups
- Using messagebox to communicate with users
- Handling errors and confirmations
- Password generation & clipboard use🔐
- Creating secure passwords using random
- Copying data automatically using pyperclip
- Reading and writing structured data
- Updating existing data safely
- Handling file errors with try/except
- Building real-world applications


This was one of the projects I enjoyed the most because of how practical it is. I essentially created a simplified version of something like a browser password manager, and it was exciting to see and understand the underlying code behind a tool that once felt quite complex. Realising that I now have the knowledge to build something like this made me feel like a true coder.
