# Linux Commands

20. To redirect the list into a file: Instead of getting output on screen we can redirect the output to a file.

cmd: $ list command > file_name 

$ ls > f001

<img width="560" height="56" alt="image" src="https://github.com/user-attachments/assets/1393514b-cb2f-416f-a74c-5ec07ed9048f" />

Now the cmd ls >directoryname/file name created a new file in the specified directoryname.

20.To read any file i.e. to see the conent of any file then

cmd: $ cat file_name

cmd: $ cat f001

<img width="509" height="1016" alt="image" src="https://github.com/user-attachments/assets/3795e7e1-181d-415e-b8cc-15beb456776c" />
<img width="425" height="1020" alt="image" src="https://github.com/user-attachments/assets/a4b30132-5b77-4d83-bb8b-482272209aa1" />

Now the file also contains the list of files and directories in /home/ec2-user.

please do create all combinations of files later ls -l, ls - al,......

If the file has content with many pages. If we use cat we need to scroll up to see.

to avoid this there is another command to see the content page wise.

21. To read any file page wise

cmd: $ more file_name

Now it loads the content of the file and after page 1 the cursor waits, after reading 1st page when we hit space, it moves to 2nd page. If we press enter it goes down line by line

<img width="331" height="1025" alt="image" src="https://github.com/user-attachments/assets/d65d0b42-fada-4541-a4f4-4d48034c26ab" />
<img width="270" height="1028" alt="image" src="https://github.com/user-attachments/assets/6f247e78-e6da-4127-97dc-01d59812605a" />
<img width="325" height="1009" alt="image" src="https://github.com/user-attachments/assets/c45f1884-763d-4429-8ced-50e3e2ea3f07" />

In the above images for 2nd and 3rd image i have pressed enter so it loaded content line wise.

22. To get first for eg 10 lines in a file

cmd: $ head -10 filename

<img width="603" height="652" alt="image" src="https://github.com/user-attachments/assets/a049431d-957b-412a-86eb-4f086dbeeef4" />


23. To see last eg 10 lines in a file

cmd: $ tail -10 filename

<img width="581" height="639" alt="image" src="https://github.com/user-attachments/assets/4d924877-97e0-4c09-9cc7-256d9af07279" />

24. To create a file and then at the same time you want to enter content in the file

cmd: $ cat > new_file_name

<img width="1044" height="230" alt="image" src="https://github.com/user-attachments/assets/686a31ab-6158-45fd-8440-bd148beab352" />

If we use cat > filename for a already existing file then it opens the file in the edit mode. enter the content you want to enter and then do cat filename to see the content of the file you just now modified. 
When we use cat for a existing file in write mode then it will overwrites the file content.
<img width="501" height="73" alt="image" src="https://github.com/user-attachments/assets/183bb201-0926-4a1b-a52d-4fdf69aea850" />

Now lets see the content in file use cat filename

<img width="513" height="123" alt="image" src="https://github.com/user-attachments/assets/63cc518a-6eeb-4aa1-9ecb-2d332d8238c1" />

25. To open any existing file in the write mode while retaining its earlier content.

cmd: $ cat >> sindhu07/f002

<img width="1294" height="160" alt="image" src="https://github.com/user-attachments/assets/627f1531-7ebe-490e-93c0-5c4381b559d1" />

26. To see how many lines in a file then

cmd: $ wc -l filename

<img width="575" height="96" alt="image" src="https://github.com/user-attachments/assets/4c6c1838-5a44-4f38-8709-8602c8f48190" />
27. To see how many words are there in a file then

cmd: $ wc -w filename

<img width="575" height="88" alt="image" src="https://github.com/user-attachments/assets/6fdb2484-50f8-4d62-a8df-8c91bf390ed9" />

27. To see how many characters are there in a file then

cmd: $ wc -c filename

<img width="524" height="104" alt="image" src="https://github.com/user-attachments/assets/2c4b8567-8860-4b62-b040-43d20e0e6812" />

28. To search a word in a file

cmd: $ grep word filename

<img width="1273" height="274" alt="image" src="https://github.com/user-attachments/assets/0ff9a497-54ca-41b8-9679-bcda17359429" />

29. To find by ignoring the case

cmd: $ grep -i word filename

<img width="705" height="109" alt="image" src="https://github.com/user-attachments/assets/1918b2ba-3af9-4cf1-a5d1-b7dfd94a28a5" />

30. To ignore a line with certain word then 

cmd: $ grep -v word filename

<img width="1173" height="371" alt="image" src="https://github.com/user-attachments/assets/06af0193-3305-42ac-a35e-422860017eaf" />

Now it didn't displayed the line with edit word. It ignored the line -v is for inverse. 

<img width="1480" height="749" alt="image" src="https://github.com/user-attachments/assets/e7e1bc6d-3b6b-4fba-a385-7697c45b16e9" />

It worked for multiple lines. In how many lines it found edit word. it didn't show those lines

31. to ignore case for the above scenario

cmd: $ grep -iv filename or $ grep -vi filename

both gives same result

<img width="1202" height="202" alt="image" src="https://github.com/user-attachments/assets/1ecbd007-8f3e-4d95-9c9b-e24a1539ebca" />

32. To copy a file to another directory

cmd: cp source_loaction desctinationdriver    [it saves with the same filename as source]

cp source_loaction desctinationdriver/newfilename [It saves with the newfilename given in the command

<img width="606" height="91" alt="image" src="https://github.com/user-attachments/assets/40936b54-3f97-4b9f-9a13-efdf30ef0198" />

33. To cut and paste i.e in linux move a  file from one location to other location

cmd: $ mv source destination

<img width="629" height="122" alt="image" src="https://github.com/user-attachments/assets/905ebe2f-eb9e-474c-a429-115888d4c4e4" />

we have moved f002 from alladi driver to sindhu subdirectory in alladi directory

if we see ls of alladi/sindhu we can see f002

34. To remame a file we use mv but here we need to give old file name and new filename

cmd: mv oldfilename newfilename

<img width="773" height="88" alt="image" src="https://github.com/user-attachments/assets/6ff1af42-c9db-4c7d-bdf7-3b8bd70b2c5c" />

35. To copy a directory

cmd: cp -r directorysource/ diredctorydestination/

<img width="688" height="185" alt="image" src="https://github.com/user-attachments/assets/54ae7eac-6b67-4a43-afb9-66ff8cccf688" />
Now alladi/sindhu should contain sindhuri directory since we are coping the sindhuri directory to alladi

<img width="692" height="193" alt="image" src="https://github.com/user-attachments/assets/07f5291b-363d-4a6e-b914-0662f96f76c4" />

36. To delete a file 

cmd: $ rm filename

<img width="662" height="188" alt="image" src="https://github.com/user-attachments/assets/e208d029-3f4a-4652-a354-f6c18566e09e" />

It removed asf002 from alladi/sindhu

we cannot back the file from linux. only system admistrator can do it

37. To remove/delete a directory

cmd: $ rm -r directory name     [this will delete the directory along with all sub directories]

<img width="504" height="50" alt="image" src="https://github.com/user-attachments/assets/55c9ce46-37cc-4dd5-b3cc-7e64ce57381e" />
<img width="696" height="190" alt="image" src="https://github.com/user-attachments/assets/fd4578bb-efd9-4388-8633-b2c307147c4f" />
38. To remove all files in a directory:

cmd: rm *    [if there are any directories then it will not remove them.
<img width="675" height="397" alt="image" src="https://github.com/user-attachments/assets/e738d0bc-07a5-4264-ac33-8be8ed247bde" />
 rm * cmd deleted all the files irrespective of the name.
but it cannot delete the directory sindhu
so sindhu is only present in the alladi

39. To remove the files in a directory with specific start letter

<img width="590" height="409" alt="image" src="https://github.com/user-attachments/assets/3d94737d-7af1-4f1f-90cf-3ba27e23fd95" />

we have created new files in directory alladi
and the we have removed all files starting with name f

40. To know what are directories there current path

cmd: $ ls -p

<img width="1894" height="279" alt="image" src="https://github.com/user-attachments/assets/8afa4cde-5f0a-4a37-8894-4ba0de08b954" />

the names that end with / are directories the others are files.


