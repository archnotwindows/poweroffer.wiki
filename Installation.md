WARNING!!! to use this software you must use a linux operating system and a firefox browser

First of all you need to install python3 or higher in your computer

Then here there are all the installation steps

1 - Install tkinter with these commands "sudo apt-get install python-tk" and "pip install tk"

2 - Install os,json and time ( but probably these libraries are already installed on your system

3 - Install lz4.block with this command "pip install lz4"

4 - download all the repository files and put the poweroffer folder in the home folder

5 - open a terminal emulator and write "crontab -e" ( if is your first time you may have to choose witch editor you wanna use)

6 - write at the end of the file this string " * * * * * /home/poweroffer/executable.sh "

7 - close the editor and save the changes

8 - search for this file "recovery.jsonlz4" and copy it's path

9 - edit the main.py file and scroll down until you see this

![percorso firefox png](https://user-images.githubusercontent.com/108471111/180058767-ddcbb454-8b26-4a76-bb4b-19684c52f989.png)

10 - replace the selected area with the path you have copied

11 - open a terminal and run the index.py file using " python3 index.py " to execute the program ( use this command every time you wanna run my program :)









