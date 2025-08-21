# Smart-car-Parking
🚗 Smart Parking Lot Management System
📘 Project Explanation

This Python project simulates a parking lot system where:

Cars can enter and exit the parking lot.

Parking spaces are limited (capacity = 4).

If the lot is full, cars are added to a waiting queue until a spot is free.

When a car exits, the next waiting car is allowed to enter.

Each car stores:

Car number

Entry time (when it entered)

Exit time (when it leaves)

The system is menu-driven (user chooses actions from a menu).

⚙️ Features

Park Car (Entry)

User enters a car number.

If space is available → car is parked, and entry time is recorded.

If full → car goes to waiting queue.

Exit Car

User enters a car number.

The system removes the car and shows:

Exit time

Parking duration (entry → exit).

If a car is waiting, the first car in queue enters automatically.

Display Parked Cars

Shows all currently parked cars with their car numbers and entry times.

Also shows the waiting queue (if any).

Quit Program

Ends the program.

🛠️ How It Works (Internally)

Linked List is used to store active parked cars dynamically.

Queue (FIFO) is used to store waiting cars.

Time module records entry and exit times (%H:%M:%S).
📌 Summary

Concept: Smart Parking with entry/exit tracking.

Data Structures: Linked list (active cars), Queue (waiting cars).

Handles overflow: Extra cars wait until a slot is free.

Tracks time: Entry and exit times for each car.
