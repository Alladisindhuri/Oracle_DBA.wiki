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

<img width="501" height="73" alt="image" src="https://github.com/user-attachments/assets/183bb201-0926-4a1b-a52d-4fdf69aea850" />

Now lets see the content in file use cat filename

<img width="513" height="123" alt="image" src="https://github.com/user-attachments/assets/63cc518a-6eeb-4aa1-9ecb-2d332d8238c1" />



