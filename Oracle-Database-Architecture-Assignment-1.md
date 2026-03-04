1. How to check SGA size


Startup

System Global Area Size:

<img width="397" height="213" alt="image" src="https://github.com/user-attachments/assets/bcc43d0f-64d5-485e-bd9d-e0c2ef01ec60" />


2. How to check database up/running 

Ps -ef | grep pmon

<img width="653" height="89" alt="image" src="https://github.com/user-attachments/assets/7c48bfeb-1794-4e73-884e-dedd386877a6" />


3. How to check Processes up/running

Ps -ef | grep smon

<img width="644" height="263" alt="image" src="https://github.com/user-attachments/assets/2aea0532-515e-4765-b03f-7aaf5202d2cf" />


4. How to check Tablespace size

Select file_id, file_name, value, tablespace_name, bytes/1024/1024 "Size in MB" from dba_data_files;

<img width="889" height="516" alt="image" src="https://github.com/user-attachments/assets/ee03062c-cdae-4524-8e1a-c266251a8d89" />


5. How to resize datafile 

Alter database datafile 'path' resize 100M;

<img width="904" height="624" alt="image" src="https://github.com/user-attachments/assets/789d9500-db76-4608-9083-c3d61eddb4bc" />



6. How to offline datafile

Alter database datafile 'path' offline;

? Why? This should just offline the datafile but why is this showing this.

<img width="1026" height="621" alt="image" src="https://github.com/user-attachments/assets/7a9c515a-f81b-40fd-abed-b3ccc5c9752f" />
?
<img width="682" height="144" alt="image" src="https://github.com/user-attachments/assets/832184aa-950a-48a3-b70e-9eeea335c173" />


7. How to change processes parameter value


Alter system set processes = 400 scope = spfile;

Restart the database. 

<img width="952" height="582" alt="image" src="https://github.com/user-attachments/assets/47997604-9e9a-494b-919f-1c2da3c59205" />


8. How to check archive location

Select name, sequence# from v$archived_log;

<img width="675" height="771" alt="image" src="https://github.com/user-attachments/assets/7b3e1c0a-395f-4cd4-862e-b26f29b7fab9" />


9. How to check datafile location

Select file_id, file_name, value, tablespace_name, bytes/1024/1024 "Size in MB" from dba_data_files;

<img width="1033" height="502" alt="image" src="https://github.com/user-attachments/assets/9129bc05-13d9-492d-b4d9-157d01a0b019" />



10. How to check controlfile location

Show parameter control_files

<img width="743" height="212" alt="image" src="https://github.com/user-attachments/assets/6acaa2ef-706c-4a0b-804c-a26effe1bc12" />


11. How to check password file location

Show parameter password file

<img width="1891" height="134" alt="image" src="https://github.com/user-attachments/assets/4cd5a676-56e0-45e0-adfc-8aef6bd37cf7" />

<img width="1864" height="73" alt="image" src="https://github.com/user-attachments/assets/6468ea77-84aa-49e4-9bb1-e57b7073074a" />


12. How to check alert log file location




13. How to check redolog file location

Select a.group#, a.members, b.member, a.sequence#, a.bytes/1024/1024 "Size in MB" from v$log a inner join v$logfile b on a.group# = d.group#;

<img width="1313" height="306" alt="image" src="https://github.com/user-attachments/assets/c731b8bd-c986-424b-9994-c5c3839fff75" />


14. How to drop tablespace

Drop tablespace dammy including content and datafiles;

<img width="1033" height="842" alt="image" src="https://github.com/user-attachments/assets/9a1ad185-d098-4b46-a3e8-2a3f200d166a" />


15. How to drop datafile

Alter tablespace dammy drop datafile 'path';

<img width="749" height="570" alt="image" src="https://github.com/user-attachments/assets/bc545138-8938-4133-a3cf-37e8810ec15e" />


16. How to create pfile from spfile

Create pfile from spfile;

<img width="295" height="105" alt="image" src="https://github.com/user-attachments/assets/13ff3d23-33a8-44db-96dd-aafd4aa78b7b" />


17. How to create spfile from pfile

Create spfile from pfile;

<img width="727" height="353" alt="image" src="https://github.com/user-attachments/assets/20cbaea6-9bd7-4cd2-8a4d-2ac8813d14a2" />

18. How to check maxsize of the datafile

Select file_id, file_name, tablespace_name, bytes/1024/1024 "Size in MB", maxbytes/1024/1024 "Maximum size in MB" from dba_data_files;

<img width="1904" height="518" alt="image" src="https://github.com/user-attachments/assets/23a4b812-1431-4e46-8296-bcb26b20b945" />


19. How to create bigfile Tablespace

Create bigfile tablespace d datafile 'path' size 10M autoextend on next 1M maxsize 1G;

<img width="997" height="327" alt="image" src="https://github.com/user-attachments/assets/f170cb68-ef59-41ca-b527-0506cc3dcb97" />


### 20. How to create temporary tablepsace

Create temporary tablespace temp2 tempfile 'path' size 10M autoextend on maxsize 100M;

<img width="1285" height="669" alt="image" src="https://github.com/user-attachments/assets/e4145564-9ec8-4702-bcf3-f0bf3bc94a9b" />


Change the default temporary tablespace from previous one to this one. 

Alter database default temporary tablespace temp2;

<img width="1045" height="213" alt="image" src="https://github.com/user-attachments/assets/f949460d-b84c-46e6-ba44-271b535891ab" />


21. How to create undo tablespace

Create undo tablespace undo3 datafile 'path' size 10M autoextend on maxsize 100M;


22. How to start database nomount

Startup nomount


23. How to start database mount

Startup mount

24. How to switch logfile

Alter system switch logfile;

25. Create tablespace myprod and datafile myprod01.dbf

Create tablespace myprod datafile 'u01/myprod01.dbf' size 10M autoextend on maxsize 100M;


26. Create user SHA

Create user SHA identified by sha default tablespace dammy;



27. Give quota 2GB to user SHA

Alter user SHA quota 2G on dammy;


28. Increase the quota size 2GB to 5GB

Alter user SHA quota 3G on dammy;


29. Give system permission to user SHA


Grant create session, create table to SHA;


30. Drop the user SHA


Drop user SHA cascade;

31. Create another user with your first name and Set myprod as default tablespace 


Create user agnivo identified by agnivo default tablespace myprod;


32. Give system privileges permission to user

Grant create session, create table to agnivo;


33. Give select, Insert privileges of Employees table to your name user

Grant Select, Insert on hr.employees to agnivo;


34. Change the password of your name user



35. How to unlock user





36. How to check user login time

Select username, last_login from dba_users;


37. how to check user last login time


Select username, last_login from dba_users;

38. How to check users object privileges

Select grantee, owner, grantor, privilege from dba_tab_privs where lower(grantee) like 'agnivo';


39. How to check users system privileges

Select grantee, privilege, admin_option from dba_sys_privs where lower(grantee) like 'agnivo';



40. How to check active and inactive session



41. How to check how many usre in database

Select username from dba_users;


42. Create a synonym for hr.employees table


 
43. Write a script to grant all privileges of hr user to your name user

Grant (select privilege from dba_tab_privs) on hr.employees ????


44. create a role rolename like Role_1
45. How to give system privileges to role_1
46. How to give object privileges to role_1
47. How to give role_1 privileges to new role
48. How to drop role
