
GearGuard — The Ultimate Maintenance Tracker
GearGuard is a smart maintenance management system that helps organizations track equipment, assign maintenance teams, and manage repair requests in one place.
The goal is simple:
Connect Equipment (what is broken), Teams (who fixes it), and Requests (what needs to be done).

Features
Equipment Management
Store machine/vehicle/computer details
Track by department, employee, and location
Default maintenance team + default technician
See all related maintenance history
Maintenance Teams
Create specialized teams (Mechanics, IT, Electricians, etc.)
Add technicians to teams
Only the correct team can pick relevant requests
Maintenance Requests
Two types:
Corrective - Breakdown / unplanned repair
Preventive -Scheduled routine checkups
Tracks:
Subject / problem
Equipment
Scheduled date
Assigned technician
Duration & status

Workflows
Breakdown Flow
User creates request
Equipment auto-fills team + category
Request starts as New
Technician/manager assigns
Moves to In Progress
Marked Repaired with hours spent
Preventive Flow
Manager creates Preventive request
Selects scheduled date
Appears on calendar for technicians

UI & Views
Kanban Board
Stages:
New
In Progress
Repaired
Scrap
Includes:
Drag & drop
Technician avatar
Overdue indicator (red)
Calendar View
Shows preventive schedule
Create maintenance by clicking a date

Smart Features
Smart button on equipment → shows all related maintenance
Badge shows number of open requests
Scrap stage marks equipment unusable

Tech Stack
Python / Django
SQLite (default)
HTML / CSS / Bootstrap or Tailwind

Setup
1. Clone the repository
   git clone https://github.com/your-username/gearguard.git
   cd gearguard

2. Create a virtual environment (recommended)
   python -m venv venv
   venv\Scripts\activate

3. Install Django
   pip install django

4. Apply migrations
   python manage.py makemigrations
   python manage.py migrate

5. Run the development server
   python manage.py runserver


Purpose
Real-world maintenance workflow
Focus on UX, not only forms
Automation + smart logic practice


Contribution

This project is open for learning and improvement. Contributions, ideas, and enhancements are welcome.
License

This project is intended for educational and hackathon use. You are free to modify and extend it for your own purposes.

Team Members:
Jyotier Vithlani
Falak Shah
Hiranshee Doshi
Tanmay Kanani





