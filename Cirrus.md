# Getting an account on Cirrus

Contact CCS to get your login details for Cirrus. These are seperate credentials from your normal unix and windows accounts. wlhelp@ceh.ac.uk or 2317.

# Connecting to Cirrus using Putty

Putty is a tool for connecting to other machines. This will open up window that shows you the cosole on Cirrus which will let you submit jobs.

1. Download and install putty <http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html>

2. Open Putty and enter "cirrus" in the host name field, then click "Open"

![putty console](https://github.com/NERC-CEH/cluster_guides/blob/master/images/putty.png)

3. When prompted enter your username and password

![Cirrus console](https://github.com/NERC-CEH/cluster_guides/blob/master/images/login_console.png)

You are now connected to Cirrus and ready to start submitting jobs

# Getting files to Cirrus using WinSCP

The easiest way to get files onto Cirrus is to use a program called WinSCP

1. Download and install WinSCP from <https://winscp.net/eng/download.php>

2. Open WinSCP and select new site fro the left hand pane. On the right select protocol 'SFTP', set the host name to 'cirrus' on port '22' and add your username and password. Once this is complete you can save this for the future by pressing save. Press login to create the connection to Cirrus.

![winscp console](https://github.com/NERC-CEH/cluster_guides/blob/master/images/winscp_console.png)

3. When you connect you will see something like this. On the left are files and folders on your PC and on the right are files and folders in your folder on Cirrus. Your space on Cirrus is limited so it is a good idea, once you are finished with a project, to move any large datafiles or output files off Cirrus. 

![winSCP explorer](https://github.com/NERC-CEH/cluster_guides/blob/master/images/winscp_explorer.png)

You are now able to move files back and forth to the cluster and create new folders for your projects

# Writing R code for Cirrus

## Need more memory?

## Need to parallelise?

# Writing a job script for Cirrus

# Etiquette on Cirrus

## Booking time

# Submitting a job to Cirrus

# Useful tricks and tips

## Daisy-chaining JAGS models

## Helpful linux commands

## Creating custom commands with .bashrc