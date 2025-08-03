Questions/ doubts

I have created a file1 which contains the list of files in ls of ec2-user. Now this say 2 files/directories.

now after a week i have added a few files to ec2 user and also deleted a file in ec2-user. Now is there any command which carefully scans, don't copy the old files and add only the new files.

i know cat > filename will just replace the file contents but think this file1 as a backup file i need old files as well as new ones. If my present ls ec2-user has some files deleted then it should not delete in my backup file1.