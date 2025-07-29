Assignment 1: 26/07/2025 : Linux Commands

1. Find your current path

To find Current path cmd(command): pwd

<img width="381" height="135" alt="image" src="https://github.com/user-attachments/assets/b7eae33c-d513-4124-89e8-46e72a1b12f9" />

2. By entering one command change your path to “/”

To change the path to root(/) cmd(command): cd /

<img width="652" height="187" alt="image" src="https://github.com/user-attachments/assets/7646a9e3-6f51-46e0-8d7f-6cce3f145a4f" />

To confirm if we have changed the path to "/" we can see the current working directory/ current path by giving cmd: pwd

<img width="540" height="162" alt="image" src="https://github.com/user-attachments/assets/f36e79cd-cf9f-424c-bed9-8914ecf4df58" />

3. Again change your path to “/home/ec2-user”

A) To change path to “/home/ec2-user” cmd: /home/ec2-user

<img width="648" height="176" alt="image" src="https://github.com/user-attachments/assets/380c2727-a289-4bd7-af19-18de211917eb" />

4. Create a directory with your first name

To create a directory cmd : mkdir **directory_name**   

cmd: mkdir alladi

<img width="627" height="367" alt="image" src="https://github.com/user-attachments/assets/82c6df14-7ebc-4ab4-b7ea-d521e449149c" />

To confirm if we have created the directory named alladi cmd: ls

<img width="583" height="190" alt="image" src="https://github.com/user-attachments/assets/971c482e-0609-41a1-8658-19c47ee81341" />

Now in the list displayed we can see the directory named **alladi** is present.

5. Create a directory along with sub directory( Parent Directory : "your last name" sub directory "sha")
To Create a directory along with its Sub directory cmd: mkdir -p **directory_name/subdirectory_name**

cmd: mkdir -p sindhuri/sha

<img width="518" height="315" alt="image" src="https://github.com/user-attachments/assets/40cd9970-01ed-4b70-978c-0564437a2767" />

<sha>

To confirm if we have created a directory **sindhuri** along with subdirectory **sha** 

First check if **sindhuri** directory is created with cmd: ls
 
<img width="568" height="138" alt="image" src="https://github.com/user-attachments/assets/94ccf402-20a3-4b06-b1d8-24a738bf1f97" />
 

Now in the list displayed we can see the directory named **sindhuri** is present.

Now check in directory **sindhrui** if sub directory **sha** is present

cmd: ls sindhuri

<img width="678" height="264" alt="image" src="https://github.com/user-attachments/assets/a7b1b819-0eb1-4349-a484-ea40a305f260" />

6. Long list all directory and files with hidden directory & files

To see all the directories and filles with hidden directories and files cmd: ls -a

<img width="952" height="694" alt="image" src="https://github.com/user-attachments/assets/6b225016-c61f-47b8-9e1a-05bac4d918ab" />


<img width="1261" height="691" alt="image" src="https://github.com/user-attachments/assets/288e544c-0bbf-4983-918e-67fd89b2f2b1" />

7. Long list in reverse order

<img width="652" height="437" alt="image" src="https://github.com/user-attachments/assets/eb0d5402-77bc-4dcb-be7b-402d99f3cb40" />


8. Redirect long list of / mount point to your <first name > directory which you had created with a file name <mylist>.

To redirect long list of / mount point to alladi directory with file name mylist
cmd: ls -rtl / > /home/ec2-user/alladi/mylist


To check if files in root mount point copied to mylist in the directory alladi
List of files present in the / mount file
<img width="605" height="569" alt="image" src="https://github.com/user-attachments/assets/75c71dca-442f-4530-ae64-5a2c33b20226" />
 List of files present in the mylist file in alladi directory
cmd: ls -rtl /home/ec2-user/alladi/mylist

<img width="642" height="127" alt="image" src="https://github.com/user-attachments/assets/029b391f-710a-438b-8c64-6db07aaea120" />
<img width="512" height="502" alt="image" src="https://github.com/user-attachments/assets/f966d64a-d918-4ad9-acb9-47ce676a548a" />

9. Copy "mylist" to "mynewlist"
To copy one file contents to another file cmd: cp source_file Destination_file

<img width="458" height="45" alt="image" src="https://github.com/user-attachments/assets/140a70f5-23c7-4a4a-b3bc-ebb9112ee96b" />

Note: Here both source and destination files are already created and 

we are in the same directory where the file present, so there is no need to enter entire path.

To confirm if we copied the file mylist to my new list

Lets check before coping vs after coping images

<img width="520" height="72" alt="image" src="https://github.com/user-attachments/assets/d2fafec4-b5fc-46b9-ad77-d87f3c6abc30" />
<img width="520" height="77" alt="image" src="https://github.com/user-attachments/assets/61115a1a-4c93-4608-83d5-f7f6833d6339" />

Now lets see the contents of mynewlist file.

<img width="669" height="563" alt="image" src="https://github.com/user-attachments/assets/112a666c-c931-4404-92bf-f3f77024ab19" />



10. Rename "mylist" to "mylist.old"

To rename a file cmd: mv old_file_name new_file_name (if we are in the same directory where the file exists we don't need to provide the full path in the command. If we are in a different directory and change the name of a file in a different directory then we need to provide the full path of the file.)

cmd: mv mylist mylist.old

<img width="488" height="118" alt="image" src="https://github.com/user-attachments/assets/6b7ca205-0483-489c-adac-bc504b1ce7c5" />

Note: here we are in the same dirwectory where mylist file is present so in the command we didn't provide the path name of the file.

11. Create a new directory with your last name and a sub directory <your location> under ec2-user directory (Using single command)

To create a new directory with lastname(sindhu) and a sub directory name your loaction(hyderabad) under ec2-user

cmd: mkdir -p sindhu/hyderabad

check current directory(i.e pwd) and make sure you are in ec2-user. Now create the new directory sindhu along with sub directory hyderabad.

<img width="607" height="717" alt="image" src="https://github.com/user-attachments/assets/9b19dd2a-354e-4e2b-b91f-2b74baeddd22" />

Now check the long list of the current (i.e ec2-user) directory. Now in the list newly created directory **sindhu** should be present.


<img width="647" height="578" alt="image" src="https://github.com/user-attachments/assets/0ffd59cb-0e48-45ad-aeae-55f76635bb77" />

Now check the list of files or directories present in the **sindhu** directory

cmd: ls -l sindhu

<img width="480" height="75" alt="image" src="https://github.com/user-attachments/assets/4108fbd6-4a55-4e19-a6d9-847e666600f4" />

By seeing the above image we can see a subdirectory **hyderabad** is present in **sindhu** directory.

12. Copy "first name" directory to "last name"/"your location" directory

lets select two directories in ec2-user. They are first_name directory **alladi** & last_name directory/location i.e **sindhu** .

<img width="690" height="621" alt="image" src="https://github.com/user-attachments/assets/105d4d69-c3ca-40d4-a81a-9d9b72d58aa8" />

Now thw command to copy first_name **alladi** directory along with its contents to last_name directory/location i.e **sindhu**

cmd: cp -r alladi/ sindhu/

Now lets see the contents of the directory(sindhu) before coping first_name(alladi) directory and after coping the first_name (alladi) directory

<img width="516" height="56" alt="image" src="https://github.com/user-attachments/assets/e2120cf0-d8ee-4a8b-b7cb-7c5b25db9dce" />
<img width="468" height="82" alt="image" src="https://github.com/user-attachments/assets/5077bc2f-2ffa-48d9-91d3-42f276a35fff" />

13. Delete <first name> directory from ec2-user directory
To delete a directory cmd: rm -r directory_name
The above command removes directory (alladi), compare the two images before executing the command and after executing the command.

<img width="603" height="655" alt="image" src="https://github.com/user-attachments/assets/5a53ef4c-4051-4e2f-9599-a491c6238252" />
<img width="553" height="623" alt="image" src="https://github.com/user-attachments/assets/cc3a3172-41b2-471c-a28c-d32bde098cf5" />

So the above command rm -r directory_name deleted the directory (alladi)

14. Redirect the output of calendar 2025 to "mynewlist" keeping all previous contain of the file
"mynewlist"

cmd: cal 2025 >> file name

here: cal 2025 >> sindhu/alladi/mylist

<img width="530" height="24" alt="image" src="https://github.com/user-attachments/assets/f91ac447-a3bb-410e-b8fc-a02b1caaed30" />

<img width="625" height="721" alt="image" src="https://github.com/user-attachments/assets/da2e24ac-0f9e-43f5-a7d4-381b1220503b" />
<img width="582" height="717" alt="image" src="https://github.com/user-attachments/assets/a84d66dc-4356-403e-9d6b-9882f4f11d90" />

By seeing the above images we can see that the above command, redirected the cal 2025 to the file mynewlist by keeping all the previous content of the file.

15. Rename "your location" directory to "your first name"

To rename the directories cmd: mv /home/user/directory_name_old /home/user/directory_name_new

here cmd: mv /home/ec2-user/hyderabad /home/ec2-user/sindhuri

<img width="804" height="94" alt="image" src="https://github.com/user-attachments/assets/522f7dd5-5f2c-49a4-9575-8e95740b665f" />

16. Move your first name directory to ec2-user directory
cmd: mv source_directory_path destination_path

cmd: mv /home/ec2-user/sindhu/alladi/ /home/ec2-user/


<img width="649" height="705" alt="image" src="https://github.com/user-attachments/assets/74223f4b-8083-4d46-bbc2-da3c2bab2e5f" />

Now in the image we can see "alladi" directory is moved from "sindhu" directory to ec2-user directory. In the list of "sindhu" directory "alladi" directory is not present. Hence we have successfully moved the directory.

17. Create a file "my commands" inside "last name" directory and type all the commands that you
had learned till date.
cmd: cat >> mycommands

<img width="707" height="630" alt="image" src="https://github.com/user-attachments/assets/d2bd0c0a-eba3-453f-aa9b-ed1377e16d5a" />

18. Append current date to the above file
cmd: date >> mycommands

<img width="1336" height="167" alt="image" src="https://github.com/user-attachments/assets/58ec60ca-b0ef-4557-9936-7a5179602e1e" />


19. Create a 0byte sized file inside "last name" directory

cmd: touch filename

<img width="480" height="143" alt="image" src="https://github.com/user-attachments/assets/2f7c6492-ca32-442b-a749-5b0ea7c5c42d" />
<img width="538" height="232" alt="image" src="https://github.com/user-attachments/assets/651774d2-6d6a-4906-8141-c5e71ae0534f" />


In above image we can see zerobyte file is created.


20. Move last name directory into your first name directory inside ec2-user
cmd: mv directory1/ directory2

<img width="414" height="65" alt="image" src="https://github.com/user-attachments/assets/94a76d80-b508-4609-a66b-57f10822d6d8" />


