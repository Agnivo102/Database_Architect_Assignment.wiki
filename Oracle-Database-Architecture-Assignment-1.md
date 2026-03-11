### 1. How to check SGA size


Startup

System Global Area Size:

<img width="397" height="213" alt="image" src="https://github.com/user-attachments/assets/bcc43d0f-64d5-485e-bd9d-e0c2ef01ec60" />


### 2. How to check database up/running 

Ps -ef | grep pmon

<img width="653" height="89" alt="image" src="https://github.com/user-attachments/assets/7c48bfeb-1794-4e73-884e-dedd386877a6" />


### 3. How to check Processes up/running

Ps -ef | grep smon

<img width="644" height="263" alt="image" src="https://github.com/user-attachments/assets/2aea0532-515e-4765-b03f-7aaf5202d2cf" />


### 4. How to check Tablespace size

Select file_id, file_name, value, tablespace_name, bytes/1024/1024 "Size in MB" from dba_data_files;

<img width="889" height="516" alt="image" src="https://github.com/user-attachments/assets/ee03062c-cdae-4524-8e1a-c266251a8d89" />


### 5. How to resize datafile 

Alter database datafile 'path' resize 100M;

<img width="904" height="624" alt="image" src="https://github.com/user-attachments/assets/789d9500-db76-4608-9083-c3d61eddb4bc" />



### 6. How to offline datafile

Alter database datafile 'path' offline;

? Why? This should just offline the datafile but why is this showing this.

<img width="1026" height="621" alt="image" src="https://github.com/user-attachments/assets/7a9c515a-f81b-40fd-abed-b3ccc5c9752f" />
?
<img width="682" height="144" alt="image" src="https://github.com/user-attachments/assets/832184aa-950a-48a3-b70e-9eeea335c173" />


### 7. How to change processes parameter value


Alter system set processes = 400 scope = spfile;

Restart the database. 

<img width="952" height="582" alt="image" src="https://github.com/user-attachments/assets/47997604-9e9a-494b-919f-1c2da3c59205" />


### 8. How to check archive location

Select name, sequence# from v$archived_log;

<img width="675" height="771" alt="image" src="https://github.com/user-attachments/assets/7b3e1c0a-395f-4cd4-862e-b26f29b7fab9" />


### 9. How to check datafile location

Select file_id, file_name, value, tablespace_name, bytes/1024/1024 "Size in MB" from dba_data_files;

<img width="1033" height="502" alt="image" src="https://github.com/user-attachments/assets/9129bc05-13d9-492d-b4d9-157d01a0b019" />



### 10. How to check controlfile location

Show parameter control_files

<img width="743" height="212" alt="image" src="https://github.com/user-attachments/assets/6acaa2ef-706c-4a0b-804c-a26effe1bc12" />


### 11. How to check password file location

Show parameter password file

<img width="1891" height="134" alt="image" src="https://github.com/user-attachments/assets/4cd5a676-56e0-45e0-adfc-8aef6bd37cf7" />

<img width="1864" height="73" alt="image" src="https://github.com/user-attachments/assets/6468ea77-84aa-49e4-9bb1-e57b7073074a" />


### 12. How to check alert log file location




### 13. How to check redolog file location

Select a.group#, a.members, b.member, a.sequence#, a.bytes/1024/1024 "Size in MB" from v$log a inner join v$logfile b on a.group# = d.group#;

<img width="1313" height="306" alt="image" src="https://github.com/user-attachments/assets/c731b8bd-c986-424b-9994-c5c3839fff75" />


### 14. How to drop tablespace

Drop tablespace dammy including content and datafiles;

<img width="1033" height="842" alt="image" src="https://github.com/user-attachments/assets/9a1ad185-d098-4b46-a3e8-2a3f200d166a" />


### 15. How to drop datafile

Alter tablespace dammy drop datafile 'path';

<img width="749" height="570" alt="image" src="https://github.com/user-attachments/assets/bc545138-8938-4133-a3cf-37e8810ec15e" />


### 16. How to create pfile from spfile

Create pfile from spfile;

<img width="295" height="105" alt="image" src="https://github.com/user-attachments/assets/13ff3d23-33a8-44db-96dd-aafd4aa78b7b" />


### 17. How to create spfile from pfile

Create spfile from pfile;

<img width="727" height="353" alt="image" src="https://github.com/user-attachments/assets/20cbaea6-9bd7-4cd2-8a4d-2ac8813d14a2" />

### 18. How to check maxsize of the datafile

Select file_id, file_name, tablespace_name, bytes/1024/1024 "Size in MB", maxbytes/1024/1024 "Maximum size in MB" from dba_data_files;

<img width="1904" height="518" alt="image" src="https://github.com/user-attachments/assets/23a4b812-1431-4e46-8296-bcb26b20b945" />


### 19. How to create bigfile Tablespace

Create bigfile tablespace d datafile 'path' size 10M autoextend on next 1M maxsize 1G;

<img width="997" height="327" alt="image" src="https://github.com/user-attachments/assets/f170cb68-ef59-41ca-b527-0506cc3dcb97" />


### 20. How to create temporary tablepsace

Create temporary tablespace temp2 tempfile 'path' size 10M autoextend on maxsize 100M;

Alter database default temporary tablespace temp2;

<img width="849" height="368" alt="image" src="https://github.com/user-attachments/assets/1e64d1c6-ab6d-462a-891c-90847b67e349" />


### 21. How to create undo tablespace

Create undo tablespace undo3 datafile 'path' size 10M autoextend on maxsize 100M;

<img width="1906" height="728" alt="image" src="https://github.com/user-attachments/assets/c7125d24-2950-439d-96b8-9042eac1fdd3" />


### 22. How to start database nomount

Startup nomount

<img width="385" height="170" alt="image" src="https://github.com/user-attachments/assets/b28eb26c-c4a0-46cd-80d5-8dfdb69f7c46" />


### 23. How to start database mount

Startup mount

<img width="402" height="187" alt="image" src="https://github.com/user-attachments/assets/0bcb6547-0c6d-4c32-aecf-77fb0a43f2cb" />


### 24. How to switch logfile

Alter system switch logfile;

<img width="1417" height="585" alt="image" src="https://github.com/user-attachments/assets/f49fd1bf-23c6-4932-a237-6b08f88b5a2e" />


### 25. Create tablespace myprod and datafile myprod01.dbf

Create tablespace myprod datafile 'u01/myprod01.dbf' size 10M autoextend on maxsize 100M;

<img width="1159" height="73" alt="image" src="https://github.com/user-attachments/assets/19f46967-6561-4ed5-9561-553b39477335" />


### 26. Create user SHA

Create user SHA identified by sha default tablespace dammy;

<img width="591" height="75" alt="image" src="https://github.com/user-attachments/assets/dd0e977c-4906-4266-b97d-9e9678d0ae4f" />

<img width="812" height="109" alt="image" src="https://github.com/user-attachments/assets/51950c12-b00c-4d62-abc6-f65670ada63c" />

### 27. Give quota 2GB to user SHA

Alter user SHA quota 2G on dammy;

<img width="358" height="78" alt="image" src="https://github.com/user-attachments/assets/cf1d0a69-a455-4dec-93f2-64941904b37a" />


### 28. Increase the quota size 2GB to 5GB

Alter user SHA quota 3G on dammy;

<img width="368" height="107" alt="image" src="https://github.com/user-attachments/assets/d8c26870-b549-4587-99a3-1e07903ae2e2" />


### 29. Give system permission to user SHA


Grant create session, create table to SHA;

<img width="449" height="81" alt="image" src="https://github.com/user-attachments/assets/4a6cfabb-fe17-4c10-8dea-22f24dd63483" />

<img width="880" height="130" alt="image" src="https://github.com/user-attachments/assets/3f68a1b0-84eb-4570-8ca8-51dd4b66743f" />


### 30. Drop the user SHA


Drop user SHA cascade;

<img width="815" height="185" alt="image" src="https://github.com/user-attachments/assets/6782acce-4054-44be-877a-c829ec5d796f" />


### 31. Create another user with your first name and Set myprod as default tablespace 


Create user agnivo identified by agnivo default tablespace myprod;

<img width="847" height="215" alt="image" src="https://github.com/user-attachments/assets/48373a8e-27c5-4ce1-83ff-c6e517cb9a06" />


### 32. Give system privileges permission to user

Grant create session, create table to agnivo;

<img width="466" height="71" alt="image" src="https://github.com/user-attachments/assets/56d4d418-0ad7-4304-8187-05cac63a8433" />

<img width="905" height="141" alt="image" src="https://github.com/user-attachments/assets/1b2c0436-5f0c-4cbf-81d2-a6abe007f232" />


### 33. Give select, Insert privileges of Employees table to your name user

Grant Select, Insert on hr.employees to agnivo;

<img width="1069" height="234" alt="image" src="https://github.com/user-attachments/assets/396f5db4-6d02-4ebd-904d-d47d12919d92" />


### 34. Change the password of your name user

Alter user agnivo identified by aghoi;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/9559f2e5-c9ec-4baa-a667-1fc6ec276871" />

### 35. How to unlock user

Alter user agnivo account unlock;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/43267d4f-0158-466d-be97-059b8e733c94" />


### 36. How to check user login time

Select username, last_login from dba_users;

<img width="798" height="141" alt="image" src="https://github.com/user-attachments/assets/9d4b0e58-9c61-45f8-96a7-d852f86dec1e" />



### 37. how to check user last login time


Select username, last_login from dba_users;

<img width="798" height="141" alt="image" src="https://github.com/user-attachments/assets/e87c9280-7540-4fc3-87fc-8350dcf39363" />


### 38. How to check users object privileges

Select grantee, owner, grantor, privilege from dba_tab_privs where lower(grantee) like 'agnivo';


### 39. How to check users system privileges

Select grantee, privilege, admin_option from dba_sys_privs where lower(grantee) like 'agnivo';

<img width="1074" height="148" alt="image" src="https://github.com/user-attachments/assets/0e25cbc3-2d13-473c-9462-bc141db28e16" />


### 40. How to check active and inactive session

V$session


### 41. How to check how many usre in database

Select count(username) from dba_users;

<img width="397" height="106" alt="image" src="https://github.com/user-attachments/assets/31094f71-36a1-4ef3-aea3-a1ca05584ffa" />



### 42. Create a synonym for hr.employees table


 
43. Write a script to grant all privileges of hr user to your name user

set heading off
set feedback off
set echo off
spool /home/oracle/grant_revoke_temp.sql
select 'revoke '||privilege||' on '||owner||'.'||table_name||' from &user_revoke_object_privileges;' from dba_tab_privs where lower(grantee) like '&user';
spool off
@/home/oracle/grant_revoke_temp.sql

spool /home/oracle/grant_revoke_temp.sql
select 'revoke '||privilege||' from &user;' from dba_sys_privs where lower(grantee) like '&user_revoke_system_privileges';
spool off
@/home/oracle/grant_revoke_temp.sql
set heading on
set feedback on


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/810a49cd-4afd-42c3-a6b2-1611966c6cdf" />

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/aa90af21-822a-455d-ace5-e111408cd6d9" />


### 44. create a role rolename like Role_1

Create role Role_1;

### 45. How to give system privileges to role_1

Grant create session to Role_1;


### 46. How to give object privileges to role_1

Grant select, delete on hr.departments to Role_1;


### 47. How to give role_1 privileges to new role

Create role role_2;
Grant Role_1 to role_2;


### 48. How to drop role

Drop role Role_1;
