# Run a command to display your current working directory path.

pwd
<img width="873" height="262" alt="image" src="https://github.com/user-attachments/assets/5a8f7ea5-4ea2-4685-b0f9-6b0ac7bdd1e7" />


# Move to /etc and verify your location.

cd etc
pwd
<img width="573" height="142" alt="image" src="https://github.com/user-attachments/assets/01ecbc9d-f404-4f3c-b751-f75863795a0e" />


# Change your directory from /etc to /usr/bin and confirm using pwd.


cd /usr/bin
pwd
<img width="575" height="127" alt="image" src="https://github.com/user-attachments/assets/93abc177-dc22-4a66-96c2-dcfc0db0acd3" />



# Move one level up from your current directory.

cd ..
<img width="475" height="115" alt="image" src="https://github.com/user-attachments/assets/af572fc5-a966-46df-a208-726b9c02904a" />


# Return to your home directory from anywhere in the filesystem using a single 
command.

cd
<img width="463" height="153" alt="image" src="https://github.com/user-attachments/assets/8c3bc2df-6969-4304-b451-24164eb7fbe9" />


# List all files and directories (including hidden ones) in your home directory.

ls -al
<img width="986" height="665" alt="image" src="https://github.com/user-attachments/assets/9263e97d-a351-412c-b252-71595e3ca012" />



# Display files in long format, showing file permissions, size, and date.

ls -l
<img width="920" height="557" alt="image" src="https://github.com/user-attachments/assets/8c1c4e5e-4e91-4187-97ef-b86d67ed7a7b" />


# List all files in /var/log sorted by modification time, with the newest first.


ls -tl
<img width="878" height="380" alt="image" src="https://github.com/user-attachments/assets/eca9e4aa-141e-4362-8639-eedbd8cf9655" />



# Create a directory named backup_files inside home directory


mkdir backup_files
<img width="889" height="204" alt="image" src="https://github.com/user-attachments/assets/8ab082c0-892d-4db0-b5cd-51f924615846" />


# Create a nested directory structure home directory/projects/java/src in a single 
command.


mkdir -p projects/java/src
<img width="747" height="337" alt="image" src="https://github.com/user-attachments/assets/e14388d7-9b59-4e72-a412-cd0f320be595" />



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