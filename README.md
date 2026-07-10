# Menu-based-shell-script

The bash shell script first prints out a menu for the user to select what system info they want. If the user enters 1 the cat command reads /proc/meminfo and displays it onto the terminal for the user to see. If the user enters 2 the system boot time is displayed /proc/stat this gets the seconds since linux epoch time the program then converts this to years, months, days, hours, minutes and seconds. If the user enters 3 it shows disk statistics by reading /proc/diskstats, filtering for device sdb with grep. If the user enters 4 the process information, including PID, PPID, and process name are displayed. If the user enters 5 it exits the program, while invalid inputs displays an error message.

<img width="716" height="1325" alt="image" src="https://github.com/user-attachments/assets/b7d342bc-fee5-4571-99e0-8dfc8b3513e6" />

Figure 1 The output of the menu based shell script for option 1.

<img width="940" height="920" alt="image" src="https://github.com/user-attachments/assets/ef966e26-a234-4e55-a734-a03be4484842" />

Figure 2 The output of the menu based shell script for option’s 2,3,4 and 5.
