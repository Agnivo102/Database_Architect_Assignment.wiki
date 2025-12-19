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

<img width="822" height="208" alt="image" src="https://github.com/user-attachments/assets/730a36cb-3562-4dd7-8965-090d8b59ded8" />



# Update the modification timestamp of log1.txt without changing its contents.

touch log1.txt

<img width="815" height="233" alt="image" src="https://github.com/user-attachments/assets/e6938f41-bafe-435f-90d7-2ec1465f2e64" />



# Display the content of the file /etc/oratab on the terminal.


cat /etc/oratab

<img width="1036" height="719" alt="image" src="https://github.com/user-attachments/assets/dcf12f41-9158-44c1-8e39-331482abd377" />



# Combine the content of part1.txt and part2.txt into a new file named final.txt.

?


# Count the number of lines, words, and characters in a file named /var/log

wc /var/log

<img width="541" height="108" alt="image" src="https://github.com/user-attachments/assets/b5ff00e0-541c-4d27-9d4e-ff2b05a25bb7" />



# Display only the number of lines in /etc/services.

wc -l /etc/services

<img width="624" height="97" alt="image" src="https://github.com/user-attachments/assets/808248b4-75bd-4526-8a99-aaa894b44544" />




# Find all lines containing the word “error” inside /var/log.

grep error /var/log 

<img width="596" height="80" alt="image" src="https://github.com/user-attachments/assets/a2b13a43-72e8-4d4f-90bb-4553a0473a3a" />




# Search recursively for the keyword “error” inside /var/log.


grep -R error /var/log

<img width="1901" height="536" alt="image" src="https://github.com/user-attachments/assets/42aaa0d7-73c9-424a-9b8c-8b4594e27876" />



# Count how many times the word “failed” appears in auth.log.


grep failed auth.log | wc -w

<img width="756" height="111" alt="image" src="https://github.com/user-attachments/assets/1f55e0d6-0f46-4bb4-9736-d499cfec82b9" />


# Copy a file named part1.txt from home location to /backup /.

<img width="906" height="167" alt="image" src="https://github.com/user-attachments/assets/f0102cee-de81-4468-8114-a5ee6ffa48ee" />


cp part1.txt /backup/

<img width="906" height="167" alt="image" src="https://github.com/user-attachments/assets/b7e9f134-b116-42e2-b90b-42d3e3778cb4" />


# Copy an entire directory /scripts (including its contents) to /backup/scripts/.

cp -r f* /scripts/ /backup/scripts/

<img width="902" height="106" alt="image" src="https://github.com/user-attachments/assets/a215183b-aa3c-4210-886b-1e106bb7e21c" />



# Rename the file part1.txt to data_old.txt.

mv part1.txt data_old.txt

<img width="825" height="119" alt="image" src="https://github.com/user-attachments/assets/f69efb3a-b894-4622-b2ff-9ac2cf10f467" />


# Move all .txt files from home directory tohome directory/backup.


mv *.txt /backup/

<img width="629" height="91" alt="image" src="https://github.com/user-attachments/assets/19e2416a-1320-403d-9c27-8110111eaefc" />


# Display the full calendar for the year 2026.

cal 2026

<img width="1059" height="891" alt="image" src="https://github.com/user-attachments/assets/a313e696-0d0c-4f05-b6dd-9a9826aee3c0" />


# Show the calendar for the current month along with the previous and next month.


cal -3

<img width="936" height="244" alt="image" src="https://github.com/user-attachments/assets/16ad0ff0-232b-4088-b4c2-88eb3dc15a9b" />
