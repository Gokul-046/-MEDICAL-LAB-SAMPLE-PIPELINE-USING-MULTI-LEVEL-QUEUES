🧪 Medical Lab Sample Pipeline Using Multi-Level Queues (C++)
📌 Project Overview

This project simulates a Medical Laboratory Sample Processing System using Multi-Level Queues in C++.
Samples are processed based on their priority to ensure critical cases are handled first.

The system is designed using FIFO queues and demonstrates real-world scheduling concepts used in hospitals and labs.

🎯 Objectives

Implement Multi-Level Queue Scheduling

Prioritize Emergency samples over Priority and Normal samples

Simulate a real-time medical lab pipeline

Practice data structures (queues) in C++

🏗️ System Design

The system maintains three separate queues:

Emergency Queue – Highest priority

Priority Queue – Medium priority

Normal Queue – Lowest priority

Processing Rule

Samples are processed in the following order:

Emergency → Priority → Normal


If a higher-priority queue is empty, the system moves to the next level.

⚙️ Features

Add samples to different priority queues

Automatically assigns unique Sample IDs

Processes samples based on priority

Displays processing details

Menu-driven console application

🧑‍💻 Technologies Used

Language: C++

Concepts:

Queue Data Structure

Multi-Level Queue Scheduling

Structures (struct)

Menu-Driven Programming

▶️ How to Run the Program
Step 1: Compile
g++ medical_lab_pipeline.cpp -o medical_lab_pipeline

Step 2: Run
./medical_lab_pipeline

📋 Sample Menu Output
1.Add Emergency Sample
2.Add Priority Sample
3.Add Normal Sample
4.Process Sample
5.Exit

🧠 Learning Outcomes

Understand priority-based scheduling

Apply queues in real-world scenarios

Improve problem-solving with C++ STL

Gain experience with system simulation

📂 Project Structure
Medical-Lab-Sample-Pipeline/
│
├── medical_lab_pipeline.cpp
├── README.md

🚀 Future Enhancements

File handling for storing processed reports

Time-based sample tracking

GUI version

Database integration

📜 License

This project is for educational purposes.

If you want, I can also:

Simplify it for college submission

Add problem statement & algorithem
