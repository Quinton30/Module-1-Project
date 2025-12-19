Module 1 Project – Smart Waste Tracker
Project Overview

Smart Waste Tracker is an IoT-based waste management solution designed to monitor trash bin fill levels in real time. The system helps city councils, campuses, and commercial buildings prevent overflowing bins, reduce fuel waste, and optimize waste collection routes through data-driven insights.

This project is developed as part of Module 1 coursework and focuses on problem validation, customer discovery, and initial system design.

Problem Statement

Traditional waste collection relies on fixed schedules and manual bin checks. This results in:

Overflowing trash bins

Unnecessary fuel consumption

Inefficient use of staff time

Lack of data for planning and optimization

Solution

Smart Waste Tracker uses IoT sensors installed in waste bins to measure fill levels and transmit data to a central dashboard.

Key features include:

Real-time bin fill monitoring

Automatic alerts when bins reach threshold levels

Web-based dashboard for centralized monitoring

Data storage for analytics and planning

Target Users

City and county waste management departments

University and school campuses

Commercial buildings and malls

Private waste collection companies

Technology Stack

Frontend

React.js

Tailwind CSS

Backend

Node.js

Express.js

JWT Authentication

Database

PostgreSQL or MongoDB

IoT & Communication

Fill-level sensors

REST / MQTT / LoRaWAN

Core Use Case

Sensor measures bin fill level periodically

Data is sent securely to the backend API

Backend stores and evaluates the data

Alerts are triggered when bins exceed capacity

Users view bin status on a dashboard and plan collection

Security Considerations

HTTPS/TLS encryption for all communication

JWT-based authentication

Hashed passwords using bcrypt

Secure device tokens for IoT sensors

Environment variables for sensitive credentials

Project Status

Problem validated through customer interviews

Initial business model defined

Software architecture designed

API and security plan drafted

Repository Structure (Planned)
Module-1-Project/
├── README.md
├── backend/
├── frontend/
├── docs/
└── .gitignore
Author

Quinton Alexandre
Module 1 – Smart Waste Tracker Project

License

This project is for educational purposes only.
