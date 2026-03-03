1. How to check SGA size


Startup

System Global Area Size:



2. How to check database up/running 

Ps -ef | grep pmon

3. How to check Processes up/running

Ps -ef | grep smon

4. How to check Tablespace size

Select file_id, file_name, value, tablespace_name, bytes/1024/1024 "Size in MB" from dba_data_files;


5. How to resize datafile 

Alter tablespace dammy datafile 'path' resize 100M;


6. How to offline datafile

Alter tablespace dammy datafile 'path' offline;


7. How to change processes parameter value


Alter system set processes = 400 scope = spfile;

Restart the database. 


8. How to check archive location

Select name, sequence# from v$archived_log;


9. How to check datafile location

Select file_id, file_name, value, tablespace_name, bytes/1024/1024 "Size in MB" from dba_data_files;


10. How to check controlfile location

Show parameter control_files



11. How to check password file location

Show parameter password file


12. How to check alert log file location




13. How to check redolog file location

Select a.group#, a.members, b.member, a.sequence#, a.bytes/1024/1024 "Size in MB" from v$log a inner join v$logfile b on a.group# = d.group#;


14. How to drop tablespace

Drop tablespace dammy including content and datafiles;

15. How to drop datafile

Alter tablespace dammy drop datafile 'path';


16. How to create pfile from spfile

Create pfile from spfile;



17. How to create spfile from pfile

Create spfile from pfile;


18. How to check maxsize of the datafile

Select file_id, file_name, tablespace_name, bytes/1024/1024 "Size in MB", maxbytes/1024/1024 "Maximum size in MB" from dba_data_files;


19. How to create bigfile Tablespace

Create bigfile tablespace d datafile 'path' size 10M autoextend on next 1M maxsize 1G;



20. How to create temporary tablepsace

Create temporary tablespace temp2 tempfile 'path' size 10M autoextend on maxsize 100M;

Change the default temporary tablespace from previous one to this one. 

Alter database default temporary tablespace temp2;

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
