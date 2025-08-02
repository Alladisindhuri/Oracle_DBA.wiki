Day2:24/7/25
# 1. Data Center
**1 Data Centers**: A data center is a facility that houses computing infrastructure—like servers, networking equipment, storage systems, and cooling systems—to support digital services, applications, and data storage. 

**2 Types of Data Centers**:

**3 On-premises**: Owned and operated by a single organization for its exclusive use.
 
**4 Cloud**: Owned and operated by cloud service providers, offering computing and storage resources to multiple customers. 

**5 Colocation**: A facility where businesses rent space and infrastructure from a third-party provider.
 
**6 Importance**: Data centers are critical for modern business operations, supporting everything from online banking and e-commerce to social media and cloud computing. 

#1.1 Data center Key Components

**1.Servers**: Physical machines that run applications and store data.

**2.Networking Equipment**: Switches, routers, firewalls for connectivity and security.

**3.Storage Systems**: SSDs, HDDs, and storage arrays for large-scale data management.

**4.Power Supply**: Redundant power (UPS systems, backup generators) for reliability.

**5.Cooling Systems**: HVAC, liquid cooling, and airflow management to control temperature.

**6.Security**: Physical (guards, cameras) and digital (firewalls, access controls).

**Downtime**:
When a server in a data center fails then it is called as downtime.
It is handled by replicating the same setup like with in the same building, different geographical area within same country, different countries.


1.Fault Domain: If a server is failed then it is switched to another server within the same data center with similar setup. 


2.Availability Domain: If a data center is not working due to natural disasters, then it will switch to a server in different data center within same country

3.Regional Domain: If a country is has outage and none of the data centers work due to crisis or war like situations, then it is switched to a server within a data center with similar setup in other countries.

# 2.1 **Linux Commands**: Lets learn about some of the Linux commands.

1. Login with the user name i.e e2c-user and hit enter.

<img width="781" height="547" alt="image" src="https://github.com/user-attachments/assets/48557396-ace6-4395-8ebe-9f4f32dc7529" />



2. Now to clear the terminal screen 

command(cmd) is: $ clear (Shortcut for clear screen is **Ctrl+l**)

<img width="715" height="579" alt="image" src="https://github.com/user-attachments/assets/4b6f6e8d-88b2-41b4-a6c6-66562773d23b" />



* Now hit enter.
<img width="877" height="572" alt="image" src="https://github.com/user-attachments/assets/84b0e864-8c40-4d15-a3d6-40c23264e1ed" />


3. To know which operating system/server we are connected to, 

cmd is: $ uname

<img width="632" height="397" alt="image" src="https://github.com/user-attachments/assets/a1c28489-4157-4647-87dd-4ad646f0832c" />

* Now hit enter.
<img width="650" height="405" alt="image" src="https://github.com/user-attachments/assets/334d6ff3-5ee7-449e-aa17-4f05f44ba7dc" />


4. To know which user we are logged in, 

cmd is: $ whoami

<img width="648" height="405" alt="image" src="https://github.com/user-attachments/assets/099b31d9-ea7e-489d-9bea-44cba6c3f588" />


* now hit enter
<img width="628" height="438" alt="image" src="https://github.com/user-attachments/assets/d46fc775-0637-4ac0-b5de-deabe7993d8c" />


5. To know the date, 

cmd is: $ Date

<img width="643" height="411" alt="image" src="https://github.com/user-attachments/assets/edade2aa-8bd1-4fef-ab96-97122c0e49dc" />


* now hit enter
<img width="647" height="408" alt="image" src="https://github.com/user-attachments/assets/f5bbee9c-829e-41ba-881d-f7be959ce224" />


6.To view calendar of this month 

cmd is: $ cal month year and hit enter

<img width="638" height="356" alt="image" src="https://github.com/user-attachments/assets/7d26a51b-6352-4f9b-9260-a3739ac96452" />
<img width="640" height="406" alt="image" src="https://github.com/user-attachments/assets/caa8a6e2-bf86-41f0-85dd-f52f0cb87906" />

7. To view calendar of entire year, 

cmd is: $ cal year and hit enter.

<img width="765" height="717" alt="image" src="https://github.com/user-attachments/assets/426f5806-9417-45e6-a4de-f22329231391" />


8. To know how long the server is running, 

cmd is: $ uptime

<img width="1331" height="683" alt="image" src="https://github.com/user-attachments/assets/c51601a9-44ae-45cf-b5e7-f063b74e0b75" />


**Note:$ in the terminal is called as Dollar prompt**

* To know the current location/directory, 

cmd is: $ pwd

<img width="1083" height="678" alt="image" src="https://github.com/user-attachments/assets/106e44ff-563c-424a-b642-68a9cd12170b" />


* In Linux, mount point is similar to the drivers in the windows operating system. /home/e2c. The first /(slash) is called root mount point.

9. To go to one step backward in /home/e2c

cmd: $ cd ..

<img width="367" height="90" alt="image" src="https://github.com/user-attachments/assets/bfe278bd-2b6d-4e89-bc35-93dee8f86c77" />


10. To go two step backwards:

cmd: $ cd ../..

<img width="447" height="210" alt="image" src="https://github.com/user-attachments/assets/18779d70-f4d9-48b1-9472-b0b261a76fc3" />

11. To go to current user location directly.

cmd: $ cd

<img width="415" height="147" alt="image" src="https://github.com/user-attachments/assets/9ce03848-e68f-463b-989c-967f8e532422" />

12. To directly go to root mount point i.e. ( / ) 

cmd: $ cd /

<img width="346" height="82" alt="image" src="https://github.com/user-attachments/assets/5f1f7b56-851a-4bac-8c90-0e435c46e6d1" />

13. To see the files and directories in the cuurent path/location.

cmd: $ ls

<img width="910" height="488" alt="image" src="https://github.com/user-attachments/assets/15678d1d-29cc-457b-97dd-98bc0a3c79c4" />

14. To see the commands in long list with all the details

cmd: $ ls -l

<img width="921" height="998" alt="image" src="https://github.com/user-attachments/assets/02ef3995-4715-46a4-9483-38646117ad30" />

Note: Things to know in the long list.
1. In ls -l output
if anything starts with letter 'd' then it is a directory. If it is anything other than letter 'd' then it is a file.

<img width="777" height="1017" alt="image" src="https://github.com/user-attachments/assets/1ae31ea0-cfcf-474e-a949-adf30c188a0d" />

2. permissions: Read(r), Write(w), Execute(x)

<img width="770" height="1016" alt="image" src="https://github.com/user-attachments/assets/2cf80d97-b11e-4496-9d7a-248774b9645a" />

Number is called octane number. If is 1 then it is a file. If it is 2 or more then it is a directory.

3. Owner of file/directory

<img width="770" height="1016" alt="image" src="https://github.com/user-attachments/assets/1e4ea44f-5a2e-4d63-9db1-ba933026d8f0" />

The above marked section indicates the owner of the file/directory

Group name is 

<img width="770" height="1023" alt="image" src="https://github.com/user-attachments/assets/a0251118-dc0e-4114-adf2-9bae2943b9fc" />

Size of the file/ directory:

<img width="770" height="1020" alt="image" src="https://github.com/user-attachments/assets/941c93e3-781d-4fd9-8803-5e747faab373" />

size number is bytes.

last modified date and time:

<img width="770" height="1023" alt="image" src="https://github.com/user-attachments/assets/252d7cd9-f5a3-443b-9a2f-f2a1d90ca98c" />

File Name:

<img width="770" height="1017" alt="image" src="https://github.com/user-attachments/assets/46a38798-666b-40e5-b63e-55cf8babed1d" />

15. To create a directory

cmd: $ mkdir directory_name

eg: $ mkdir sha001

$ mkdir u001

$ mkdir U001

there two different dirrectories because linux is case sensitive. u and U are different.

<img width="1858" height="281" alt="image" src="https://github.com/user-attachments/assets/cfc783ce-7bb4-494c-8955-c06bc27680b0" />

16. To sort the list of files/directories according to time of modification.

cmd: ls -tl

<img width="980" height="987" alt="image" src="https://github.com/user-attachments/assets/506d739d-9f70-42b3-94f1-7f1459c4e5d7" />
<img width="1207" height="1016" alt="image" src="https://github.com/user-attachments/assets/fa9860b3-0ad0-45c2-a2a4-3a4a68802125" />

to view the file/directory we have just now created then we need to scroll up.

to avoid that we can use reverse sorting command rtl

16. To see the list of files in reverse time wise order

cmd: $ ls -rtl

<img width="637" height="982" alt="image" src="https://github.com/user-attachments/assets/b7ef98cf-80c7-4ba0-8434-3eee8fe726d4" />

17. To see the hidden files: 

cmd: $ ls -a

this command shows hidden files along with the regular files.

To identify the hidden file we need to look for the name of file/directory. If it starts with dot ' . ' then it is hidden.

<img width="1878" height="433" alt="image" src="https://github.com/user-attachments/assets/f0a03124-52f4-49e9-8710-e5b64317e1cb" />

17. To see hidden files in a long list view then 

cmd: ls -al

<img width="956" height="1022" alt="image" src="https://github.com/user-attachments/assets/b50a28af-de48-45ff-bb75-0e81c8fd6a56" />

** long list -l can be get in many combination based on requirement. i.e for hidden ls -a, for sort list ls -tl, for reverse time list ls - rtl, for hidden with long list ls -al **

18. To create sub directory in a directory:

cmd: $ mkdir mkdir directory_name/sub directory_name

By the above command we can create a sub directory only if directory is already created.

If there is a directory already created then we can use this command to create a subdirectory in that directory. In the above in 15th step we have create a directory sha001. now lets us create a sub directory in it.

<img width="531" height="69" alt="image" src="https://github.com/user-attachments/assets/eef9c9d1-5bc0-4286-a4bf-aa9ae79f30f3" />

<img width="1866" height="420" alt="image" src="https://github.com/user-attachments/assets/8f802aae-934f-4947-bccb-a629848b4fbd" />

$ ls directoryname/directorypath  : gives the list of directories & files in that directory

ls sha001 : shows the list of files/directory present in that location


19. To create a new directory along with its sub directory.

cmd: $ mkdir -p new_directory_name/new_sub_directory_name

<img width="596" height="98" alt="image" src="https://github.com/user-attachments/assets/174e30a4-bbb0-462b-beb4-e6bcf277a839" />

<img width="1833" height="391" alt="image" src="https://github.com/user-attachments/assets/a790f7b1-0591-4a53-9f92-a8972906693d" />
<img width="1862" height="315" alt="image" src="https://github.com/user-attachments/assets/9dc19f25-bf4b-4ac0-a76c-f9bbea9662e5" />
























***
