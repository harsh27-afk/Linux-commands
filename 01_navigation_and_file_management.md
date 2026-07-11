# 1. pwd (print working directory)

- prints the absolute path of the directory u are i presently ! absolute means from root folder i.e /

pwd
/home/harsh/projects/devops

- pwd -p : prints physical directory : helps if using symbolic link 
- ln command will be covered later 

- A symbolic link is a shortcut which points to original folder 
 - eg: actual folder : /home/harsh/projects/devops

 creating a softlink : ln -s /home/harsh/projects/devops /devops
                                relative source         relative destination

now /devops points to /home/harsh/projects/devops its not another copy ! 

similarly symbolic link can be created for files in same syntax just mention the extensions 

we also have hardlink but it will be covered later imp diff b/w softlink and hardlink

* Scenarios: 

1) Before deleting any file or folder check pwd , similar named files or folders in different locations may     confuse u and u might delete something actually imp.


===========================================================================================

# 2. ls : (list)

- answers what is present inside current directory 

- ls : list content in present directory

- ls -l : (long list) display info like permission , owner, group , size, last modified , no. of links

- ls -a : list everything including hidden files and folders, the one staring with . !

- hidden files and folders start with .   /.git

- la -la : show long listing for all including hidden stuff 

- ls -lh : human readable 100000 becomes 1GB and all

- ls -ltr :  l - long listing , -t: sort by modification (new first) , r - reverse order
final output : Oldest files first, newest files at the bottom.

- ls -R : recursively list everything , like content of sub-folders and all 

drwxr-xr-x 2 harsh developers 4096 Jul 9 10:30 logs

2 = no. of hardlinks 
harsh= owner
developers = group 

l
t
r
a
h

==========================================================================================

# 3. cd (change directory)

- cd /home/devops/some_folder

- Absolute path : starts from / , root folder 

- relative path : starts from ur current direstory

- . means current directory

- cp logs.txt ./new_log.txt

- cd ../bash/script.tsv  .. means one directlry above current directory 

- A user is asssociated with a folder in /home  like /harsh , he can do stuff in that /harsh only to 
  to switch to home directory for harsh which is /harsh from anywhere he can do
  cd ~

- cd - : return to previous directory

===========================================================================================

# 4. tree : 
displays the entire project structure in good line structure and all , compared to ls -R

sudo apt install tree       apt is the package manager for ubuntu os, for centOS its yum 

- tree 

- tree -L 2 : till depth of 2 from current directory

- tree -d : only see nested directories not files

- tree -a : see hidden folders and files as well

- tree -I /folder_name : ignores the mentioned folder , eg: ignore /node_modules

- tree -L 2 -I "node_modules|.git|dist"


===================================================================================

# 5. 














