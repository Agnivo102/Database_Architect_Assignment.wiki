# Run a command to display your current working directory path.

pwd

# Move to /etc and verify your location.

cd ..
cd etc
pwd

# Change your directory from /etc to /usr/bin and confirm using pwd.

cd ..
cd usr/bin
pwd

# Move one level up from your current directory.

cd ..


# Return to your home directory from anywhere in the filesystem using a single 
command.

cd


# List all files and directories (including hidden ones) in your home directory.

ls -al



# Display files in long format, showing file permissions, size, and date.

ls -l


# List all files in /var/log sorted by modification time, with the newest first.


ls -tl



# Create a directory named backup_files inside home directory


mkdir backup_files


# Create a nested directory structure home directory/projects/java/src in a single 
command.


mkdir -p projects/java/src



# Create three empty files: log1.txt, log2.txt, and log3.txt in the current directory.


touch log1.txt log2.txt log3.txt



# Update the modification timestamp of log1.txt without changing its contents.

touch log1.txt



# Display the content of the file /etc/oratab on the terminal.


ls -l /etc/oratab



# Combine the content of part1.txt and part2.txt into a new file named final.txt.

?


# Count the number of lines, words, and characters in a file named /var/log

wc /var/log




# Display only the number of lines in /etc/services.

wc -l /etc/services




# Find all lines containing the word “error” inside /var/log.

grep error /var/log | wc -l




# Search recursively for the keyword “error” inside /var/log.


grep -R error /var/log



# Count how many times the word “failed” appears in auth.log.


grep failed auth.log | wc -w


# Copy a file named part1.txt from home location to /backup /.


cp part1.txt /backup/


# Copy an entire directory /scripts (including its contents) to /backup/scripts/.

cp -r * /backup/scripts/



# Rename the file part1.txt to data_old.txt.

mv part1.txt data_old.txt


# Move all .txt files from home directory tohome directory/backup.


mv *.txt /backup/


# Display the full calendar for the year 2026.

cal 2026


# Show the calendar for the current month along with the previous and next month.


cal -3