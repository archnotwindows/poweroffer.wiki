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

8 - edit the main.py file and scroll down until you see this

![percorso firefox](https://user-images.githubusercontent.com/108471111/180057871-643f9b32-e2fe-4cf0-8888-d14623b85736.png)




