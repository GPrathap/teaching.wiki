You can access the Linux machines in the lab remotely using [Splashtop](https://www.splashtop.com/). For this, you need to download the [Splashtop Business App](https://www.splashtop.com/downloads) for your OS (Windows or Mac, free).

Then, make sure you read the [Splashtop UoL guide](splashtop.pdf), explaining the steps necessary for you to log in and use a machine. Pick one of the available ubuntu machines:
![screenshot](splashtop-shot.jpg)

Log in with user `computing` and password `computing`. In a terminal, run:
1. `sudo apt update && sudo apt upgrade`
2. `sudo apt install ros-melodic-uol-cmp3103m ros-melodic-desktop`
3. close your terminal and open a new one, to ensure the environment is correctly configured

Now all required software should be available for you to use.

## Transfer files

To transfer files between the remote machine and your local one, please use the University's OneDrive, by logging into it in your remote machine's browser. However, for source code, you should be using an online repository like github.com to store your code between sessions. Read more about [[git and github]].