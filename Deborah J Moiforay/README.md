 Asycino Library Management Simulation

This project demonstrates a simple asynchronous library system built with Python using the asyncio module. It simulates multiple users borrowing and returning books concurrently.

 Features
Asynchronous book borrowing and returning
Simulated delay to mimic real-world operations
Concurrent user interactions using asyncio.gather
Simple in-memory data storage
 How It Works

The system maintains a list of books, where each book has:

id: Unique identifier
title: Name of the book
available: Availability status (True/False)
Key Functions
borrow_book(user_id: int, book_id: int)
Checks if a book exists
Verifies availability
Marks the book as borrowed if available
Returns a status message
return_book(user_id: int, book_id: int)
Checks if a book exists
Marks the book as available again
Returns a status message
simulate_users()
Simulates multiple users performing actions concurrently:
Borrowing the same book
Returning a book
Attempting to borrow again
Uses asyncio.gather() to run tasks in parallel
 Example Scenario

The simulation runs the following actions concurrently:

User 1 borrows Book 1
User 2 tries to borrow the same book
User 1 returns the book
User 3 attempts to borrow the book again

Because the operations are asynchronous, the order of execution may vary.

 How to Run
Requirements
Python 3.7+
Run the script
python your_script_name.py
 Example Output
User 1 borrowed Python Basics
User 2: Book not available
User 1 returned Python Basics
User 3 borrowed Python Basics

(Note: Output order may vary due to concurrency.)

 Limitations
No database (data stored in memory only)
No locking mechanism (possible race conditions in real-world scenarios)
Not thread-safe for production use
 Possible Improvements
Add locking (e.g., asyncio.Lock) to prevent race conditions
Use a database for persistent storage
Expand book metadata (author, genre, etc.)
Add user authentication
 License

This project is for educational purposes and is free to use.