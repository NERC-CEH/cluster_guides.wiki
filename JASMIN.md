* [What is JASMIN?](#what-is-jasmin)
* [Getting an account to access JASMIN](#getting-an-account-to-access-jasmin)
* [Connecting to JASMIN with Putty and WinSCP](#connecting-to-jasmin-with-putty-and-winscp)
  * [Pagent (required)](#pagent-required)
  * [WinSCP](#winscp)
  * [Putty](#putty)
* [Writing R code for LOTUS](#writing-r-code-for-lotus)
  * [R script](#r-script)
  * [Job file](#job-file)
    * [Job arrays](#job-arrays)
    * [Understanding queues](#understanding-queues)
    * [Job options](#job-options)
* [Tips and tricks](#tips-and-tricks)
  * [Useful commands](#useful-commands)

# What is JASMIN

JASMIN in a large computer system based in Harwell. JASMIN is made up of a number of different computing facilities one of which is the LOTUS cluster. This help documentation focuses mainly on LOTUS.

From the [JASMIN website](http://www.jasmin.ac.uk/what-is-jasmin/), "*The JASMIN facility is a 'super-data-cluster' which delivers infrastructure for data analysis. In technical terms it is half super-computer and half data-centre and as such provides a globally unique computational environment. JASMIN is funded by the Natural Environment Research Council (NERC) and the UK Space Agency (UKSA) and delivered by the Science and Technology Facilities Council.*"

# Getting an account to access JASMIN

To get access to JASMIN, and any of the computer resources within it, you must first get a CEDA (Centre for Environmental Data Analysis) account. Once you have a CEDA account you can then apply to use JASMIN (a little complicated, I know).

Details on how to apply for a CEDA account, and subsequently a JASMIN account can be found here: <http://www.jasmin.ac.uk/workflow/> (1 - [Get a CEDA account](http://www.jasmin.ac.uk/workflow/get-ceda-account/); 2 - [Get a JASMIN account](http://www.jasmin.ac.uk/workflow/get-jasmin-account/)). Past users from CEH have found that this can be a slow process so if you do not hear back in two days contact CEDA by email to get things moved along.

# Connecting to JASMIN with Putty and WinSCP

Connecting to JASMIN and LOTUS is relatively straight forward from a computer that is in CEH. If you try to connect form an outside computer you will get an error message like "*Server unexpectedly closed network connection*". When using JASMIN you will need to set up SSH keys. This is like a password, but your computer takes care of it rather than you having to remembering it. To get an SSH key working you need to create it on your computer and then let JASMIN know what it is. 

## SSH keys

1. The first step is to create an SSH key, to do this follow these instructions - <http://www.jasmin.ac.uk/workflow/ssh-keys/ssh-key-windows/>

2. Second, register the key you created with your *My CEDA* account - <http://www.jasmin.ac.uk/workflow/ssh-keys/registering-your-ssh-key/>

3. Finally you want to add your key to Pagent (see below)

## Pagent (required)

Pagent is a piece of software that looks after your SSH keys and hands them over to servers as and when they are requested. You can [download Pagent here](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html). 

Once you have downloaded and installed pagent launch the program - you will need to do this every time before connecting to JASMIN - and click 'Add Key'

![Pagent dialogue](https://github.com/NERC-CEH/cluster_guides/blob/master/images/pagent_dialogue.png)

Then select the SSH key which you [created earlier](#ssh-keys)

![add SSH](https://github.com/NERC-CEH/cluster_guides/blob/master/images/addSSH.png)

## WinSCP

WinSCP is a tool for moving files between your computer and the JASMIN data-servers.

1 - Download and install WinSCP from <https://winscp.net/eng/download.php>

2 - Open WinSCP and select new site from the left hand pane. On the right select protocol 'SFTP', set the host name to 'jasmin-xfer1.ceda.ac.uk' on port '22' and add your username. Once this is complete you can save this for the future by pressing save. Make sure pagent is running with your SSH key loaded then press login to create the connection.

![jasmin winscp1](https://github.com/NERC-CEH/cluster_guides/blob/master/images/winscp_jasmin1.png)

If you do not have pagent running, or your SSH key is not recognised you will get an error like this

![jasmin winscp connection error](https://github.com/NERC-CEH/cluster_guides/blob/master/images/winscp_jasmin_error.png)

Make sure [pagent](#pagent) is running, and your key is loaded. Also make sure that your key is correct in your [My CEDA account](#ssh-keys)

3 - When you connect you will see something like this. On the left are files and folders on your PC and on the right are files and folders in your folder on JASMIN. Your space on JASMIN is limited so it is a good idea, once you are finished with a project, to move any large datafiles or output files off Cirrus. 

![jasmin WinSCP explorer](https://github.com/NERC-CEH/cluster_guides/blob/master/images/winscp_jasmin_explorer.png)

You are now able to move files back and forth to JASMIN and create new folders for your projects

## Putty

Putty is a tool for connecting to other machines. This will open up window that shows you the console on LOTUS which will let you submit jobs.

1. Download and install putty <http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html>

2. Open Putty and enter "<USERNAME>@jasmin-login1.ceda.ac.uk" in the host name field, putting your username before the '@' symbol. Make sure the connection type is SSH

![putty_jasmin](https://github.com/NERC-CEH/cluster_guides/blob/master/images/putty_jasmin2.png)

3. Navigate the menus on the left-hand side to Connection > SSH > Auth and check the box that says 'Allow agent forwarding'. In the same section select your SSH key in the browse box

![putty_jasmin](https://github.com/NERC-CEH/cluster_guides/blob/master/images/putty_jasmin1.png)

4. You can save these setting for the future by going back to the session screen and clicking 'save'

5. Click 'Open' to connect and you should see the following console

![jasmin_console](https://github.com/NERC-CEH/cluster_guides/blob/master/images/putty_jasmin_console1.png)

6. You are now on the jasmin login server. You can tell which machine you are on be the text the left of the cursor, above it reads 'jasmin-login1'. From here we need to navigate to the part of JASMIN that we want to use. To navigate to LOTUS enter 'ssh lotus.jc.rl.ac.uk'. If this does not work, or you keep getting asked for a password this is because your SSH key is not working properly. Ensure Pagent is running and your SSH key is loaded in Pagent, also check that you have turned on agent forwarding (see step 3). If successful you should now see this console

IMAGE HERE

7. You are now ready to start submitting jobs to LOTUS

# Writing R code for LOTUS

## R script

## Job file

### Job arrays

### Understanding queues

### Job options

# Tips and tricks

## Useful commands
