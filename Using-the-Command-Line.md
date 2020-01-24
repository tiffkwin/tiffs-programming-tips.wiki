Note: This will not work for Windows.

### Index
1. [Viewing The Files In A Directory - ls](#viewing-the-files-in-a-directory---ls)
2. [Changing Directories - cd](#changing-directories---cd)
3. [Making a New Directory - mkdir](#making-a-new-directory---mkdir)
4. [Making a New File - touch](#making-a-new-file---touch)
5. [Removing a Directory or File - rm](#removing-a-directory-or-file---rm)

### Example File Structure
![Example File Structure](https://github.com/tiffkwin/tiffs-programming-tips/blob/master/filestructure.png) 

### Viewing the Files in a Directory - ls
Use the `ls` command to list the files in a directory. 
1. To **list the files in the directory that you are currently in** aka the **current working directory (CWD)**, just enter `ls`. 
2. To **list the files in a specific directory** that may not necessarily be the CWD, enter `ls [path]` where [path] is the file path of the directory you want to view.
3. Example

   ![ls command](https://github.com/tiffkwin/tiffs-programming-tips/blob/master/ls.png)
### Changing Directories - cd
Use the `cd` command to change the directory (folder) that you are currently in.
1. To **change directories**, enter `cd [path]` where [path] is the file path of the directory you want to navigate into.
2. To **navigate back** into the parent directory of the CWD, use the command `cd ..`.
3. Example

   ![cd command](https://github.com/tiffkwin/tiffs-programming-tips/blob/master/cd.png)
   
   **Note**: Notice how the path of the CWD changes from `nguyenti16@pungo:\~>` to `nguyenti16@pungo:\~/2530>`
### Making a New Directory - mkdir
Use the `mkdir` command to make a new directory.
1. To **make a new folder in the CWD**, use the command `mkdir [dirname]` where [dirname] is the name of the directory that you want to create.
2. To **make a new folder in a specific directory** that may not necessarily be the CWD, use the command `mkdir [path]/[dirname]` where [path] is the file path of the directory you want to create the new folder in and [dirname] is the name of the new directory.
3. Example 

   ![mkdir command](https://github.com/tiffkwin/tiffs-programming-tips/blob/master/mkdir.png)
   
### Making a New File - touch
Use the `touch` command to make a new file.
1. To **make a new file in the CWD**, use the command `touch [filename]` where [filename] is the name of the file that you want to create.
2. To **make a new file in a specific directory** that may not necessarily be the CWD, use the command `touch [path]/[filename]` where [path] is the file path of the directory you want to create the new file in and [filename] is the name of the new file.
3. Example 

   ![touch command](https://github.com/tiffkwin/tiffs-programming-tips/blob/master/mkdir.png)
   
### Removing a Directory or File - rm
