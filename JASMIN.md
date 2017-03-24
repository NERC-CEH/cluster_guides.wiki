# Contents
* [What is JASMIN?](#what-is-jasmin)
* [Getting an account to access JASMIN](#getting-an-account-to-access-jasmin)
* [Connecting to JASMIN](#connecting-to-jasmin)
  * [SSH keys](#ssh-keys)
  * [MobaXterm (recommended if using windows)](#mobaxterm-recommended-if-using-windows)
  * [WinSCP](#winscp)
    * [Converting SSH key to WinSCP compatible SSH key](#converting-ssh-key-to-winscp-compatible-ssh-key)
    * [Setup WinSCP](#setup-winscp)
  * [Putty](#putty)
* [Writing R code for LOTUS](#writing-r-code-for-lotus)
  * [R script](#an-r-example)
  * [Job file](#job-file)
    * [Job arrays](#job-arrays)
    * [Understanding queues](#understanding-queues)
    * [Job options](#job-options)
* [Tips and tricks](#tips-and-tricks)
  * [Useful commands](#useful-commands)
* [Data Storage](#data-storage)
  * [Home Directory](#home-directory)
  * [Group Workspace](#group-workspace)
  * [Scatch and Temporary](#scratch-and-temporary)
* [JASMIN Scientific Analysis Servers](#jasmin-scientific-analysis-servers)

# What is JASMIN

JASMIN in a large computer system based in Harwell. JASMIN is made up of a number of different computing facilities one of which is the LOTUS cluster. This help documentation focuses mainly on LOTUS.

From the [JASMIN website](http://www.jasmin.ac.uk/what-is-jasmin/), "*The JASMIN facility is a 'super-data-cluster' which delivers infrastructure for data analysis. In technical terms it is half super-computer and half data-centre and as such provides a globally unique computational environment. JASMIN is funded by the Natural Environment Research Council (NERC) and the UK Space Agency (UKSA) and delivered by the Science and Technology Facilities Council.*"

# Getting an account to access JASMIN

The process for getting a JASMIN account has been streamlined so that you apply directly for a JASMIN account via the [JASMIN Account Portal](https://accounts.jasmin.ac.uk/). The process for applying for a JASMIN account involves filling in an online application form, verifying your email address and then waiting on approval. On approval you will receive an email saying your application has been accepted and inviting you to complete your account creation. It is important to note that at this stage you will be required to register your public SSH key with JASMIN (see section on SSH key below). 

Official documentation on how to apply for a JASMIN account can be found on here: <http://help.ceda.ac.uk/article/4435-get-a-jasmin-account> including a [video tutorial](https://www.youtube.com/watch?v=UMrUB7UKNcc&index=2&list=PLyBwrm7gQcuV3I1zrI8Rop2WgEP6vPXJL)

Historically to get access to JASMIN you first had apply for a CEDA (Centre for Environmental Data Analysis) account and then using your CEDA account had to apply for access to use JASMIN. You may encounter documentation online that refers to this process for accessing JASMIN however you should ignore these outdated instructions and follow the new procedure outlined in the documentation linked above. 

# Connecting to JASMIN

Connecting to JASMIN and LOTUS is relatively straight forward from a computer that is in CEH. If you try to connect form an outside computer you will get an error message like "*Server unexpectedly closed network connection*". When using JASMIN you will need to set up SSH keys.

## SSH keys

An SSH key is like a password, but your computer takes care of it rather than you having to remembering it (although you have to remember the passphrase that is associated with the ssh key). To get an SSH key working you need to create it on your computer and then let JASMIN know what it is. When created an SSH key has two parts 1) the private key which is only used locally on your computer and 2) the public key which is the part of the key that you register with JASMIN.

1. First create an SSH key by following these instructions - <http://help.ceda.ac.uk/article/185-generate-ssh-key-pair>.

2. Second, copy the public part of key into the SSH public key box on the account creation form in the final step of creating your JASMIN account.

3. Finally load/register your private key with the SSH software you are using on your computer to connect to JASMIN (e.g. MobaXterm/WinSCP)

## MobaXterm (recommended if using windows)

[MobaXterm](http://help.ceda.ac.uk/article/188-mobaxterm) is the software recommended for windows users wanting to connect to JASMIN, while unix/linux users should be able to connect and use JASMIN via any terminal that supports ssh and ssh key generation. MobaXterm allows you to login to JASMIN via SSH and also provides basic FTP facilities for transferring files from/to JASMIN, although in our experience it is better to use a dedicated FTP client such as WinSCP (see section below) for transferring files as it is faster, more stable and also preserves the date modified attributes of the file.

You can [download the free home edition of MobaXterm here](http://mobaxterm.mobatek.net/download-home-edition.html).

Instructions provided by CEDA for logging in to JASMIN via MobaXterm can be found here: <http://help.ceda.ac.uk/article/187-login>.

If you want to create the connection to JASMIN as a saved session in MobaXterm then you can do this by following these steps

1. Click on the New session button at the top of the MobaXterm main window or choose New Session from the Sessions option on the menu at the top of the window.
2. Select SSH in menu at the top session settings window that appears

![MobaXterm SSH session settings](https://github.com/NERC-CEH/cluster_guides/blob/master/images/mobaxterm_ssh_sess_settings.png)

3. Enter the JASMIN login server address `jasmin-login1.ceda.ac.uk` into the Remote host field
4. Check the Specify username field and enter your JASMIN username in the box to the left
5. Ensure that the port is set to `22`
6. Click on Advanced SSH settings tabs in the middle of the window
7. Check "Use private key" box in the Advanced SSH settings area and then in the box to the left enter the path to private key or alternative click on the document icon at the right of the box to open a browser window and navigate to the file
8. Click OK
9. You should be prompted for your ssh passphrase when you attempt to login
10. If it worked you should now be on the jasmin login server and the prompt to the left of the cursor should read  `username@jasmin-login1` (where username is your username).
11. From here we need to navigate to the part of JASMIN that we want to use. To navigate to LOTUS enter `ssh lotus.jc.rl.ac.uk` if successful the prompt should now read `username@lotus`.
12. You are now ready to start submitting jobs to LOTUS

If you can get onto the jasmin login server but not lotus it is most likely an issue with your ssh credentials not being passed correctly. Check the main MobaXterm SSH settings by selecting configuration from the settings menu at the top of the MobaXterm window.

![MobaXterm main SSH settings](https://github.com/NERC-CEH/cluster_guides/blob/master/images/mobaxterm_ssh_settings.png)

Click on the SSH tab and then ensure that the 'Use internal SSH agent "MobAgent"' and 'Forward SSH agents' boxes are both checked and that your ssh keys are listed in the 'Load following keys in MobAgent' box

## WinSCP

WinSCP is a File Transfer Protocol (FTP) tool used for moving files between your computer and other servers such as the JASMIN data-servers. You can download and install WinSCP from <https://winscp.net/eng/download.php>

### Converting SSH key to WinSCP compatible SSH key
Unfortunately WinSCP is not compatible with the openSSH SSH key you generated previously (if you followed the CEDA instructions) and therefore to allow WinSCP to connect with the JASMIN data server you will need to make a alternative version of your private key that WinSCP can use.

To convert your openSSH key to a winSCP compatible SSH key you can use the MobaXterm SSH Key Generator that comes with MobaXterm:

![MobaKeyGen](https://github.com/NERC-CEH/cluster_guides/blob/master/images/mobaKeyGen.png)

1. Select MobaKeyGen from the tools menu in MobaXterm
2. Click the load button or choose load private key from the file menu
3. Browse to your existing openSSH key
4. Enter the passphrase for the key
5. If successful you should see some text showing the key in the top section of the window and the save private key button should now no longer be greyed out
6. Click the save private key button, browse to the location where you want to store the new private key and give it a name that makes sense

### Setup WinSCP

1 - Open WinSCP and select new site from the left hand pane. On the right select protocol 'SFTP', set the host name to `jasmin-xfer1.ceda.ac.uk` on port `22` and add your username. 

![jasmin winscp1](https://github.com/NERC-CEH/cluster_guides/blob/master/images/winscp_jasmin1.png)

2 - Click on the advanced button and then select SSH authentication from the menu on the left of the advanced site settings

![WinSCP SSH Authetication](https://github.com/NERC-CEH/cluster_guides/blob/master/images/winscp_ssh_key.png)

3 - Check the "Allow agent forwarding" box and then in the private key file field below click the dots at the right hand side of the box to open a browser window. Navigate in the browser window to the WinSCP compatible version of the SSH key you created (should end with .ppk), select it and then exit the advanced settings

4 - Click the save button to save these connection details for future use

5 - Click the Login button. You may see an authentication banner saying that the system is monitor and restricted to authorised users, if so click continue (you can check the never show this banner again option before clicking continue if you want).

6 - You should now be prompted for you ssh key passphase

7 - When you connect you will see something like this. On the left are files and folders on your PC and on the right are files and folders in your folder on JASMIN. Your space on JASMIN is limited so it is a good idea, once you are finished with a project, to move any large datafiles or output files off JASMIN. 

![jasmin WinSCP explorer](https://github.com/NERC-CEH/cluster_guides/blob/master/images/winscp_jasmin_explorer.png)

You are now able to move files back and forth to JASMIN and create new folders for your projects.

For more information on the data storage options available see the [Data Storage](#data-storage) information below.

# Writing R code for LOTUS

Writing R code to run on LOTUS does not need to be complicated and in most cases only requires a few small changes to the code that you have written to work on your own computer. There are usually two reasons you have come to use the cluster:

You need more memory - The data you are working with, or the model you are using is large and on your PC you experience crashes, error messages relating to memory, or you computer becomes so slow you can't do anything else with it. Your first step should always be to think about how you can be more efficient. Can you analyse your data in subsets? Do you need all of the data (i.e. can you remove columns)? Are there other models you could use. If these don't work, carry on reading.

You need to parallelise - The job you have comprises of many smaller tasks that are independent. For example you need to run an analysis on hundreds of images, thousands of species, or tens of thousands of rivers. These problems are 'parallel problems'. The cluster allows you to run hundreds of tasks in parallel, potentially offering big time savings. 

If you are looking to parllelise a task you run the first thing you need to do is find your loop. This is the part of your code where you would normally loop through each of your tasks (e.g. species/years/rivers) in series. It is best to find the lowest level loop and parallelise across this. For example if you are modelling the distribution of 10 species for each of 10 years than you could parallelise across species, or better parallelise across species-year combinations. Paralellising at the lowest level allows you to make better use of large clusters. In the previous example if you parallelise across species you can run all 10 species in parallel speeding your code up by x10. However if you parallelised across species-year combinations you could run all these in parallel speeding up your code by x100.

## An R example

Here is a very simple example in R. This is what your script might look like already: you have an analysis and at some point you have a loop that applies a method multiple times, each being independent of the others.

```r
x <- 5

y_master <- NULL

# Here is my loop
for(i in 1:100000){

  y <- (x * i) + rnorm(1)

  y_master <- c(y_master, y)

}

write.csv(y_master, file = 'myresults.csv')
```

We need to make a few changes to this script to make it work with the job system on Lotus. Firstly the R script needs to be set up to run *one* task rather than all the tasks. To choose which task we are doing we will use an index file which is passed to the R script from the job scheduler. We will come back to this index in a momen but for now this is the R code you need to add to access it.

```r
index <- as.numeric(commandArgs(trailingOnly = TRUE))[1]
```

Now that I have the index I can re-write the code above to include this and use it to choose the task to run. I will also include a line at the end to close the R session and instead of writing out all of the results at once I am now going to write the data out to file as we go.

```r
index <- as.numeric(commandArgs(trailingOnly = TRUE))[1]

x <- 5

y_master <- NULL

i <- 1:100000[index]

y <- (x * i) + rnorm(1)

write.csv(y, file = 'myresults.csv', append = TRUE)

quit(save = 'no', runLast = FALSE)
```

This is a trivial example but hopefully it gives you an idea of how you should re-write your code. Here is a slightly more complex example to highlight a few more points. In this code I am running models for UK ant species.

* You can use the index value to read in parameters from a csv, as I do here. You could also use this to read in elements from a list in R.
* You load packages just as you would normally
* You can source code that is in your work-space and save files, just as you would on your own PC
* Add in `print` and `str` calls on important object as this will help with debugging

```r
# load required libraries
require(sparta);
require(R2jags);
require(LearnBayes);
require(lattice);
require(reshape2)

# location of dataset and output location
data_dir <-"data"

### SET A NEW OUTPUT FOLDER FOR TESTING ###
output_folder <- 'output'

### read in the data file
load(paste(data_dir, "/", 'Ants_150709_Cleaned_Data.rdata', sep = ""))

# Get job index
index <- as.numeric(commandArgs(trailingOnly = TRUE))[1]
str(index)

parameters <- read.csv('roster.csv')[index,]
print(parameters)

if(parameters$start == 1){
  
  ###  First organise data into visits
  visitData <- formatOccData(taxa = taxa_data$CONCEPT,
                             site = taxa_data$TO_GRIDREF,
                             time_period = taxa_data$TO_STARTDATE)
  # Run the model
  out <- occDetFunc(taxa_name = as.character(parameters$species),
                    occDetdata = visitData$occDetdata,
                    spp_vis = visitData$spp_vis,
                    write_results = FALSE,
                    n_chains = 1, 
                    n_iterations = length(parameters$start:parameters$end), 
                    burnin = 0, 
                    thinning = 3,
                    nyr = 2,
                    modeltype = c('sparta'))  
  
  # save the output
  save(out, file = file.path(output_folder,
                             paste0(paste(parameters$species,
                                          parameters$end,
                                          parameters$chain,
                                          sep = '_'),
                                    '.rdata')))
} else {
  
  source('daisy_chain_functions.R')
  
  # get the path to the previous output
  filename <- file.path(output_folder,
                        paste0(paste(parameters$species,
                                     parameters$start - 1,
                                     parameters$chain,
                                     sep = '_'),
                               '.rdata'))
  # run the daisy
  out <- daisy(rdataFile = filename,
        outDir = output_folder,
        filename = paste0(paste(parameters$species,
                                parameters$end,
                                parameters$chain,
                                sep = '_'),
                          '.rdata'),
        n.iter = length(parameters$start:parameters$end),
        n.thin = 3,
        total.it = NULL,
        quiet = FALSE)
  
}

quit(save = 'no', runLast = FALSE)
```

Once you have an R script ready to run you need to create a [job script](#job-file)

## A python example

## Job file

A job file tells the job scheduler about your job, this includes information about how long your job will take, how many processors you need, how much memory you need and which queue you are submitting to.

Here is an example

```
#!/bin/bash
#BSUB -q short-serial
#BSUB -n 1
#BSUB -W 01:00
#BSUB -R "rusage[mem=4000]"
#BSUB -J Test_R_Job
#BSUB -oo R-%J-%I.o
#BSUB -eo R-%J-%I.e
module add R/3.2.1 
R CMD BATCH "--args ${LSB_JOBINDEX}" --no-restore --no-save my_Rscript.R "console${LSB_JOBINDEX}.Rout"
```

* `-q short-serial` - I want my job to go to the short-serial queue
* `-n 1` - My job needs 1 core/cpu
* `-W 01:00` - My job will take 1 hour, if it takes longer than this terminate it [23:15 = 23 hours 15 minutes, note that this is different than on Cirrus]
* `-R "rusage[mem=4000]"` - My jobs each need 4000Mb (4GB) of RAM (memory). This is actually the default so this line could be omitted. If you need more that 4GB this line must be included, specifying the amount you need
* `-J Test_R_Job[1-1000]` - Call my job 'Test_R_Job' and make it a 'job array'
* `-oo R-%J-%I.o` and `-eo R-%J-%I.e` - Write out two different log files to help debugging
* `module add R/3.2.1` - Load other programmes/modules that my script needs
* `R CMD BATCH "--args ${LSB_JOBINDEX}" --no-restore --no-save my_Rscript.R "console${LSB_JOBINDEX}.Rout"` - Run my R script passing the index of the job-array. Don't load any previous R sessions and don't save the R session. Save the console output for debugging in a file named with the index of the job-array.

There are a couple of things to note here, see below, for more information visit the [Lotus help pages](http://help.ceda.ac.uk/article/113-submit-jobs).

### Job arrays

Job arrays are how you create your parallel jobs and pass the index values to your R script.

`job_name[1-1000]` - Specifies a job array containing 1000 jobs with index values 1, 2, 3 ... 1000
`job_name[1-1000:10]` - The `:10` specifies the step between each index value. This will result in a job array containing 99 jobs; 1, 11, 21, ... 991
`job_name[1,3-5,76]` - This will submit custom values; 1, 3, 4, 5, 76
`job_name[1-1000]%20` - This is as the first example but a maximum of 20 jobs will be run at any one time

### Wall times

Wall times specify how long your job will take. In the case of a job array this is the time for each job not the entire job array. If you job exceeds the wall time it will be terminated by the system, so you might think to give your job a very long wall time but this is not usually a good idea as the longer your wall time the lower priority the scheduler is going to give your job. It is best to specify your wall time as the shortest time in which you are 100% confident you job will finish. Note also that different queues have limits on wall time (see below)

### Understanding queues

Queues are in place to ensure that your job is given the correct priority. Lotus has 5 main queues:

`short-serial`
`long-serial`
`par-single`
`par-multi`
`high-mem`

You can find out more information [on the Lotus pages](http://help.ceda.ac.uk/article/274-lotus-queues). In general you are likely to use `short-serial` for parallel problems and `high-mem` for memory problems. The `par-` queues are for parallel jobs where your tasks need to talk with one another.

# Tips and tricks

## Useful commands

When trying to review queues, jobs, and job arrays from the console it can be hard to get the data in a format that is easy to read. Here a few tips for commands that can help.

`busers` - a simple summary of everything that you have running.

`bqueues` - a summary of total activity of all of the queues. This includes all users not just you.

`bjobs` - a (sometimes hard to read) summary of all the jobs you have running. If you have a job array then each index in the array is displayed on a different line.

`bjobs -A` - as above but combines array jobs into one line.

`bjobs -J my_job` - as `bjobs` but only for jobs with the name "my_job".

`bjobs -q short-serial` - only shows jobs in the queue "short-serial".

`bjobs -sum -J my_job` - USEFUL - gives a summary like `busers` but only for jobs with the name "my_job" this is handy when you are running more than one job.

`bjobs -W` - Gives the resource use of jobs.

Stopping jobs is really important when something goes wrong but it is not always easy to remove just the jobs you want

`bkill 0` - *CAUTION* - terminates every job you have on LOTUS.

`bkill -J my_job 0` - terminates all jobs with the name "my_job".

# Data Storage

There are three main data storage options when using JASMIN/Lotus, however they differ in the amount storage available, the duration that files can be stored, where they can be accessed from and the whether you need to apply for access in the first place. It is best to familiarise yourself with the different options and their constraints so that you use the storage areas effective and avoid problems and/or data loss. It should be noted that the data storage options are not really meant for the long-term storage of data but rather for the temporary storage of data files and output files during the running of analaysis. Once your analysis is complete you should copy the files you want/need back to CEH's internal storage network before removing the files from the JASMIN storage network making the space available for future analyses.

## Home Directory
Each user has a home directory located at `/home/users/<user_id>`. The directory has a default **quota of 10GB** but you can temporarily exceed this quota for brief periods of time however if you continue to exceed this quota for longer periods of time you will be prevented from  adding more files or running jobs. Your home directory is accessible from most of the interactive and batch computing resources provided, even the JASMIN login server.

For smaller analyses or those that don't produce much output then your home directory should provide sufficient space and this will probably be the easiest location to store your output. For larger analyses it is recommended to use a [group workspace](#group-workspace)

For more information on the home directory see <http://help.ceda.ac.uk/article/176-storage>

## Group Workspace

Group Workspaces (GWSs) are portions of disk allocated for particular projects to manage themselves, enabling collaborating scientists to share network accessible storage on JASMIN. In order to use a group workspace you first need to request access to a group workspace.

CEH has a couple of group workspaces (`ceh_generic` & `cehhmf`) that users from CEH can apply for access to. The `cehhmf` workspace is restricted to use for CEH's Hydrological Modelling and Forecasting and therefore will only be appropriate for a subset of CEH users while the `ceh_generic` workspace is for wider use and is probably the workspace most users within CEH should apply for access to if they need more space than provided by the home directory. When you apply you should have an idea of how much data storage space you will need to conduct your analyses.

The group workspaces are located at `/group_workspaces` and are distributed between 4 sub-directories (`cems`,`cems2`,`jasmin`,`jasmin2`). The paths to the two CEH group workspaces are `/group_workspaces/jasmin/cehhmf` and `/group_workspaces/jasmin2/ceh_generic` for the Hydrological modelling and generic workspaces respectively.

It should be noted that the GWSs are not accessible from the JASMIN login servers. If you are going to be doing analyses that use/produce large data files then you should really use a group workspace for your data storage.

For more information on Group Workspaces see <http://help.ceda.ac.uk/article/199-introduction-to-group-workspaces>

## Scratch and Temporary

The Scratch directory, located at `/work/scratch`, is a temporary file space that is shared across the entire LOTUS cluster and the scientific analysis servers. It is meant to be a location where any intermediate data files (i.e. files created and used during the analysis but are not ultimately required at the end) can be stored to be accessible by all processes. It should be noted that there is **only 4TB of "scratch storage" for all users** so it is not suitable for the storage of large files. **When using the "scratch" space please create a sub-directory (e.g. `/work/scratch/<user_id>`) and write your data there**.

The local temporary directories, located at `/tmp` on each cluster node, are similar to the Scratch storage but are local to each cluster node rather than being available to all nodes and therefore files stored in these locations will only be accessible to processes on that node. The `/tmp` storage should only be used for storing small temporary files that only need to be read by local processes.

It is important that is you use the `/work/scatch` or `/tmp` storage locations your **job(s) delete any files stored therein upon completion.**

For more information on the Scratch and temporary storage see <http://help.ceda.ac.uk/article/176-storage>

# JASMIN Scientific Analysis Servers

Scientific analysis servers are designed for interactive and ad-hoc analysis of data in group workspaces, the CEDA archives and users' home directories.  For long running and resource intensive jobs users are required to use  the LOTUS cluster which offers better I/O performance, parallelism and scheduling.

Access to the scientific analysis servers is restricted to ssh login from hosts inside the RAL firewall, so access from outside needs to be achieved via one of the JASMIN login gateway machines. The addresses for these servers are; `jasmin-sci1.ceda.ac.uk`, `jasmin-sci2.ceda.ac.uk`, and `jasmin-sci3.ceda.ac.uk`.

For information on using the JASMIN Scientific Analysis Servers see here: <http://help.ceda.ac.uk/article/121-sci-servers>