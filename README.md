                                                                              Daily User Log Archiver
     This project is a Linux automation tool that generates a detailed system log every time the terminal opens.
     It captures important system information, stores logs with timestamps, archives old logs, creates weekly compressed backups, and maintains a monthly summary.

    What This Program Does
    The Daily User Log Archiver performs the following tasks automatically:

    Creates a new log file every time the terminal is opened
    Records:
    System uptime
    Top CPU-consuming processes
    Disk usage
    Current list of logs
    Archives log files older than 7 days
    Compresses archived logs weekly as .tar.gz
    Maintains a monthly_summary.txt with timestamps of every log creation
    Stores everything neatly inside ~/daily_logs
    This ensures you always have a clean, organized history of your system activity without manually running any commands.
