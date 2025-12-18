⏰ Analog & Digital Clock using Java (AWT & Swing)
📌 Project Overview

This project is a Java-based Analog and Digital Clock application developed using AWT and Swing.
It displays a real-time analog clock, digital clock, and calendar (date, month, year) in a single graphical window.

The application uses multithreading to continuously update the clock every second.

🎯 Objectives

To understand Java GUI programming

To implement real-time clock logic

To use multithreading with Runnable

To practice Graphics drawing using AWT

To display analog + digital clock together

🛠️ Technologies Used

Java

AWT

Swing

Multithreading

Graphics API

Date & Calendar API

🖥️ Application Features

Real-time Analog Clock

Real-time Digital Clock

Displays Date, Month, and Year

Smooth second, minute, and hour hand movement

Attractive GUI design using shapes and colors

Auto-updates every second using a thread

⚙️ How It Works

The program fetches the current system time using Date and Calendar

Clock hands are calculated using coordinates

Graphics class is used to draw:

Clock circles

Clock hands

Calendar layout

A separate thread refreshes the screen every 1 second

The UI updates continuously without freezing

🧵 Multithreading Logic

The class implements Runnable

A thread runs continuously:

Thread.sleep(1000);


repaint() updates the clock every second

🖌️ GUI Components Used

JFrame

JPanel

Graphics

Color

Font

📂 Project Structure
Analog-Digital-Clock
│
├── Psdude.java
└── README.md

🚀 How to Run the Project

Clone the repository:

git clone https://github.com/your-username/Analog-Digital-Clock.git


Open the project in Eclipse / IntelliJ / NetBeans

Compile and run:

javac Psdude.java
java Psdude

📸 Output

Analog clock with moving hands

Digital clock showing hours, minutes, seconds

Calendar showing day, month, and year

👨‍💻 Author

Kush Shrivastava
MCA Student | Java Developer

📚 Learning Outcomes

Deep understanding of Java Graphics

Real-time application development

Thread handling in GUI applications

Coordinate-based drawing logic

Event-driven repaint mechanism

🏆 Use Case

MCA / BCA Final Year Project

Java GUI Practice Project

Interview Demonstration Project

Academic Submission


🔥 Interview Tip (VERY IMPORTANT)

Explain your clock project

Say:

“This project uses Java AWT and Swing to create a real-time analog and digital clock.
Multithreading is used to update the clock every second.
The Graphics class is used to draw clock hands and layout dynamically based on system time.”

<img width="1211" height="975" alt="Screenshot 2025-12-18 235533" src="https://github.com/user-attachments/assets/bbb67517-9530-4219-ab7d-1be092c99400" />

