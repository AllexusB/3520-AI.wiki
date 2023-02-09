Welcome to the 3520-AI wiki!

| Command | Flags/Params |  Author |  Description/Notes                                         |                 
| ------- | ------------ | ------- |  --------------------------------------------------------- |
| [cat](https://github.com/bgdiekhoff/CPSC-3520-Intro-AI/wiki/*nix-Terminal-Commands-Wiki#cat)| file| Benjamin Diekhoff|  Concatenates a file(s) and displays results|
|  |-n \<number>  |B. Diekhoff | Set the number of lines to read from the file   |   
|  |file1.txt file2.txt  | Allexus Bain | Concatenates both files  |       
|[cd](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#cd)  | directory | A. Bain | Change directory   | 
| |\<no input> | A. Bain | Home directory|
| |~ | A. Bain| Home directory |
| |..| A. Bain| Return to previous directory |
|[chmod](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#chmod)  | file/dir | A. Bain |Changes the file mode to MODE  | 
|[cp](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#cp)  | file 1 file 2 | A. Bain |Copies file to designated destination   |  
|[grep](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#grep)  | keyword file | A. Bain |Searches for string patterns   |
| | -l | A. Bain| Only file names with selected lines are printed | 
|[head](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#head)  | file | A. Bain |Print the first 10 lines to standard output for each file   | 
| |-n | A. Bain| Print the specified value of lines instead of 10 |
|[help](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#help)  | command | A. Bain |Command line Assistance. Type "help --'command name'" for more info   | 
|[history](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#history)  |  | A. Bain |Print a list of previous inputted strings   | 
|[less](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#less)  | file | A. Bain |Read files one page at a time   | 
|[ls](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#ls)  |  | A. Bain |List files in current directory |
| |-a| A. Bain | List all files, including those starting with "." |
| |-l| A. Bain | Format as a long list |
| |-h| A. Bain | Print human readable info | 
|[mkdir](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#mkdir)  | directory | A. Bain |Create a directory   | 
|[mv](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#mv)  | file 1 file 2 | A. Bain |Move or rename file/directory  | 
|[pwd](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#pwd)  |  | A. Bain |Print working directory  | 
|[rm](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#rm)  | file | A. Bain |Remove or unlink file|
| |-r| A. Bain |Recursively remove directories and their content  |
| |fil*e| A. Bain | ? |
| |*file| A. Bain | Remove all except |
| |file*| A. Bain | Remove specific file | 
|[split](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#split)  | file | A. Bain | Split files into 1000 lines per file  |
| |-b| A. Bain | Include byte size in output |
| |-l| A. Bain | Include records or number lines in output | 
|[sort](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#sort)  | file | A. Bain | Group data alphabetically/numerically | 
|[tail](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#tail)  | file | A. Bain | Print the last 10 lines of the file to standard output | 
| |-n| A. Bain | Output for the last NUM lines instead |
|[touch](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#touch)  | file | A. Bain |Update access and modification times to current time   | 
| |-m| A. Bain | Only change the modification time |
| |-a| A. Bain | Only change the access time |
|[!](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#-2)  | | A. Bain |Can be used in conjunction with other symbols. e.g. "!#"   | 
|[who](https://github.com/AllexusB/3520-AI/wiki/%2Anix-terminal-commands/_edit#who)  |  | A. Bain | Display information on currently logged in users | 


|  |  |  |   |   
 
# Cat
The 'cat' command in the *nix terminal is used to concatenate and display the contents of one or more files. It can also be used to create new files or to append the contents of one file to another. The command can be used in the following way:  
`cat [options] [file_name(s)]`  
 
For example, to display the contents of a file named 'test2.txt', you would enter:  
`cat test2.txt`  
 
![image](https://user-images.githubusercontent.com/116583927/215142292-31a76dff-d220-45b6-b3f7-caaf6f058879.png)
 
## Flags and parameters  
### -n
The -n flag is an option for the 'cat' command that causes it to number each line of the output. This is useful when displaying the contents of a file, as it allows you to easily reference specific lines of the file. For example, if you wanted to display the contents of a file named 'test.txt' with line numbers, you would enter:  
`cat -n test.txt`
 
This would display the contents of the file with line numbers in front of each line, like this:
![image](https://user-images.githubusercontent.com/116583927/215142855-cb3466e4-f935-42e3-aa1e-6445aa248687.png)  
 
### multiple files
You can also use the command to concatenate multiple files and display the result, for example:  
`cat file1.txt file2.txt`  
![image](https://user-images.githubusercontent.com/116583927/215142733-98edf031-5a67-43a2-beee-fa6722af9a12.png)
 
 
 
# cd
Change directory.  
 
## Flags and Parameters  
### ~  
Home directory.   
 
### ..
Return to previous directory. 


# chmod
Changes the file mode to MODE.  


# cp
Copies file to designated destination.  
 

# grep
Searches for string patterns.  
 
## Flags and Parameters  
### -l
Only file names with selected lines are printed.  


# head
Print the first 10 lines to standard output for each file.  
 
## Flags and Parameters  
### -n 
Print the specified value of lines instead of 10.  



# help
Command line Assistance. 
Type "help --'command name'" for more info.  
 


# history
Print a list of previous inputted strings.  



# less
Read files one page at a time.  



# ls
List files in current directory.  
 
## Flags and Parameters  
### -a
List all files, including those starting with "."   
 
### -l
Format files as a long list 

### -h
Print human readable info.


# mkdir
Create a directory.  



# mv
Move or rename file/directory.  
  


# pwd
Print working directory.  
 


# rm
Remove or unlink file.  
 
## Flags and Parameters  
### -r 
Recursively remove directories and their content.   
 
### fil*e
Unknown flag type. 

### *file
Remove all except.

### file*
Remove specific file 



# split
Split files into 1000 lines per file.  
 
## Flags and Parameters  
### -b  
Include byte size in output. 
 
### -l 
Include records or number lines in output. 



# sort
Group data alphabetically/numerically.  



# tail
Print the last 10 lines of the file to standard output.  
 
## Flags and Parameters  
### -n 
Output for the last NUM lines instead.  



# touch
Update access and modification times to current time.  
 
## Flags and Parameters  
### -m  
Only change the modification time.   
 
### -a  
Only change the access time. 


# !
Can be used in conjunction with other symbols. 
e.g. "!#".  
  


# who
Display information on currently logged in users.  

