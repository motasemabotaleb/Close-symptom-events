# Close Symptom Events - Bash Monitoring Project

## Overview
This project simulates a real-world monitoring system scenario where events are generated from different servers and linked to incident tickets.

When an incident is resolved (closed), the related event must also be closed. However, sometimes the monitoring system still shows the event as open even though the incident is already closed.

This Bash script checks the real incident status and creates a new file with the correct event status.

---

## Project Objective
The main objective of this project is to:
- Read incident number from the user
- Check the real incident status from the source file (ticket_status)
- If the incident is still open → do nothing and display status
- If the incident is closed → create a new file and write the correct event status
- Ensure monitoring data consistency

This simulates real-world SysAdmin / Cloud / Monitoring automation tasks.

---

## Project Structure

Close-symptom-events/

project                # Main Bash script  
ticket_status         # Contains real incident status  
events_tickets.txt    # Maps incident numbers to event IDs  
events_status.txt     # Current monitoring event status (may be incorrect)  
new_events_status.txt # Output file created by script  
README.md             # Project documentation  

---

## Files Description

### ticket_status
Contains the real and correct status of incidents.

Example:
INC0000401355 opened  
INC0000401340 closed  
INC0000401356 closed  

This file is considered the Source of Truth.

---

### events_tickets.txt
Maps incident numbers to event IDs.

Example:
INC0000401355 6192fd9a-9b03-71ec-01b9-0a4e23470000  
INC0000401340 6192fd9a-9b03-71ec-01b9-0a4e23454213  

---

### events_status.txt
Represents the current event status in the monitoring tool.

This status may be incorrect and is not trusted.

---

### project (Bash Script)
This script performs the following steps:

1. Prompts the user to enter an incident number
2. Checks if the incident exists in ticket_status
3. If the incident does not exist → prints error message
4. If the incident is open → prints that the event is still open
5. If the incident is closed → creates new_events_status.txt
6. Writes the event ID and correct status (closed)

---

## How to Run

Make the script executable:
chmod +x project

Run the script:
./project

---

## Example Run

Enter Incident Number: INC0000401340

Event ID: 6192fd9a-9b03-71ec-01b9-0a4e23454213  
Status: closed  
File new_events_status.txt created successfully  

---

## Output File Example

new_events_status.txt

6192fd9a-9b03-71ec-01b9-0a4e23454213 closed  

---

## Technologies Used

Bash Scripting  
Linux Command Line  
awk  
File Processing  
Automation  

---

## Real-World Use Case

This project simulates real monitoring systems such as:

Nagios  
Zabbix  
ServiceNow  
Cloud Monitoring Tools  

Where automation scripts ensure monitoring data consistency.

---

## Skills Demonstrated

Bash scripting  
Linux administration  
File parsing  
Text processing using awk  
Automation logic  
Monitoring concepts  

---

## Author

Motasem Mohamed  
Cloud Architect Trainee – ITI 9-Month Program  

---

## Future Improvements

Handle multiple incidents automatically  
Add logging system  
Add error handling  
Schedule script using cron job  
