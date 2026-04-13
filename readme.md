This script is designed to monitor the Oracle database alert log and identify any ORA- errors that have occurred within the past 8 hours. It scans the alert log file, filters entries based on the specified time window, and extracts relevant error messages.

Once the errors are identified, the script compiles them into a structured report and automatically sends an email notification to the configured recipients. This helps database administrators proactively detect and respond to issues, ensuring timely troubleshooting and improved database health monitoring.
