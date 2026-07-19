

Smart Device Management System

This project is a **Python-based simulation of smart home devices**, built to demonstrate core **object-oriented programming (OOP)** concepts such as inheritance, encapsulation, and polymorphism. It provides an interactive console menu where users can control devices like lights, cameras, and sensors.

 Project Overview
The system models three types of smart devices:
- **Smart Light** – adjustable brightness between 0–100%.  
- **Security Camera** – start or stop recording with user input.  
- **Temperature Sensor** – read and display room temperature.  

All devices inherit from a common `SmartDevice` base class, which manages power status and device information. Each subclass extends functionality with unique features.

 Task Summary
The program allows users to:
- Turn devices on or off.  
- Display device information.  
- Read temperature values.  
- Adjust brightness levels.  
- Start or stop camera recording.  

It uses a simple text-based menu to simulate smart home management, making it a practical example for learning OOP in Python.

### How to Run
1. **Clone the repository**  
   ```bash
   git clone https://github.com/your-username/smart-device_management_system.git
   cd smart-device_management_system
   ```

2. **Run the program**  
   ```bash
   python smart_devices.py
   ```

3. **Use the interactive menu**  
   - Choose options (1–7) to  manage devices.

Exit anytime by selecting option 7.
