# Contents

* [Getting an account on Cirrus](#getting-an-account-on-cirrus)
* [Connecting to Cirrus using Putty](#connecting-to-cirrus-using-putty)
* [Getting files to Cirrus using WinSCP](#getting-files-to-cirrus-using-winscp)
* [What is Cirrus?](#what-is-cirrus)
* [Writing R code for Cirrus](#writing-r-code-for-cirrus)
    * [Need more memory?](#need-more-memory)
    * [Need to parallelise?](#need-to-parallelise)
* [Writing a job script for Cirrus](#writing-a-job-script-for-cirrus)
* [Etiquette on Cirrus](#etiquette-on-cirrus)
    * [Booking time](#booking-time)
* [Submitting a job to Cirrus](#submitting-a-job-to-cirrus)
* [Useful tricks and tips](#useful-tricks-and-tips)
    * [Daisy-chaining JAGS models](#daisy-chaining-jags-models)
    * [Parallelising across chains in JAGS](#parallelising-across-chains-in-jags) 
    * [Helpful linux commands](#helpful-linux-commands)
    * [Creating custom commands with .bashrc](#creating-custom-commands-with-bashrc)

# Getting an account on Cirrus

Contact CCS to get your login details for Cirrus. These are seperate credentials from your normal unix and windows accounts. wlhelp@ceh.ac.uk or 2317.

# Connecting to Cirrus using Putty

Putty is a tool for connecting to other machines. This will open up window that shows you the cosole on Cirrus which will let you submit jobs.

1. Download and install putty <http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html>

2. Open Putty and enter "cirrus" in the host name field, then click "Open"

![putty console](https://github.com/NERC-CEH/cluster_guides/blob/master/images/putty.png)

3. When prompted enter your username and password

![Cirrus console](https://github.com/NERC-CEH/cluster_guides/blob/master/images/login_console.png)

You are now connected to Cirrus and ready to start submitting jobs.

4. To save time connecting in future, create a shortcut to Putty, right-click the shortcut icon, and choose 'Properties'. On the 'Shortcut' tab, under 'Target', type the location of the Putty program, your username, and your password, e.g.
`\Desktop\putty.exe olipes@cirrus -pw XXXXXXX`
where `XXXXXXX` is your password, and `-pw` is a flag indicating that the password follows.

# Getting files to Cirrus using WinSCP

The easiest way to get files onto Cirrus is to use a program called WinSCP

1. Download and install WinSCP from <https://winscp.net/eng/download.php>

2. Open WinSCP and select new site from the left hand pane. On the right select protocol 'SFTP', set the host name to 'cirrus' on port '22' and add your username and password. Once this is complete you can save this for the future by pressing save. Press login to create the connection to Cirrus.

![winscp console](https://github.com/NERC-CEH/cluster_guides/blob/master/images/winscp_console.png)

3. When you connect you will see something like this. On the left are files and folders on your PC and on the right are files and folders in your folder on Cirrus. Your space on Cirrus is limited so it is a good idea, once you are finished with a project, to move any large datafiles or output files off Cirrus. 

![winSCP explorer](https://github.com/NERC-CEH/cluster_guides/blob/master/images/winscp_explorer.png)

You are now able to move files back and forth to the cluster and create new folders for your projects

# What is Cirrus?

Cirrus is a cluster computer, which you can think of as a small network of computers that can talk to eachother very quickly and have shared storage space. A cluster is made up of a master node and slave nodes. The master node is the computer in the network that is in charge and tells the other computers - slave nodes - what to do. When you login to the cluster and submit jobs this is done on the master node, your jobs are then distributed to the slave nodes to be run.

Cirrus has 2 sets of slave nodes so when you come to submit a job you will need to choose which of these two sets you want to submit to:

* **r410** This slave set includes 12 computers, each with 101.5 GB RAM memory and 12 cores (a.k.a CPUs). Total 1218 GB memory, 144 cores.

* **r630** This slave set includes 8 computers, each with 135.2 GB RAM memory and 16 cores. Total 1081 GB memory, 128 cores.

You can find out more information on the [Cirrus web interface](https://cirrus.nwl.ac.uk/) (you will need your Cirrus login). Which slave set you want to use will largely depend on the workload on the cluster at the time.

# Writing R code for Cirrus

Writing R code to run on Cirrus does not need to be complicated and in most cases only requires a few small changes to the code that you have written to work on your own computer. There are ususally two reasons you have come to use the cluster:

1. **You need more memory** - The data you are working with, or the model you are using is large and on your PC you experience crashes, error messages relating to memory, or your computer becomes so slow you can't do anything else with it. Your first step should always be to think about how you can can be more efficient. Can you analyse your data in subsets? do you need all of the data (ie can you remove columns)? Are there other models you could use. If these dont work then see the section [Need more memory?](#need-more-memory)

2. **You need to parallelise** - The job you have comprises of many smaller tasks that are independent. For example you need to run an analysis on hundreds of images, thousands of species, or tens of thousands of rivers. These problems are 'parallel problems'. The cluster allows you to run hundreds of tasks in parallel, potentially offering big time savings. For more information see the section below on [Need to parallelise](#need-to-parallelise)

## Need more memory?

The R630 systems have 128gb of memory, but a few gig is needed for the OS (etc.).  However if more than one job is running on the system then that will reduce the amount of memory available.  Try using the following in your job file,

#PBS -l nodes=1:ppn=16
#PBS -l mem=120gb
#PBS -l walltime=480:00:00
#PBS -q r630-longq

This should reserve one node for a job, giving the best change of it working.  

## Need to parallelise?

If you are looking to parllelise a task you run in R the first thing you need to do is find your loop. This is the part of your code where you would normally loop through each of your tasks (e.g. species/years/rivers) in series. It is best to find the lowest level loop and parallelise across this. For example if you are modelling the distribution of 10 species for each of 10 years than you could parallelise across species, or better parallelise across species-year combinations. Paralellising at the lowest level allows you to make better use of large clusters. In the previous example if you parallelise across species you can run all 10 species in parallel speeding your code up by x10. However if you parallelised across species-year combinations you could run all these in parallel speeding up your code by x100. 

Once you have found your lowest level loop you then need to re-write the loop as a function and add some additional code to tell the cluster how to run the code. Here is an example:

**Original code**
```r
x <- 5

y_master <- NULL

# Here is my loop
for(i in 1:100000){

  y <- x + rnorm(1)
  
  y_master <- c(y_master, y)

}
```


**Convert for cluster**
```r
# Example for parallelising on the Cirrus cluster
# load snowfall library needed for running R on
# the cluster
library(snowfall) 

# Initialise a the cluster across Cirrus nodes
# You do not need to edit these lines
hosts<-as.character(read.table(Sys.getenv('PBS_NODEFILE'),header=FALSE)[,1]) # read the nodes to use
sfSetMaxCPUs(length(hosts)) # ensure that snowfall can cope with this many hosts
sfInit(parallel=TRUE,type="MPI",cpus=length(hosts),useRscript=TRUE) # initialise the connection

x <- 5

# Export data to cluster - Note there is also a function sfExportAll()
sfExport("x",local=FALSE)

# If you load packages you will also need to export those
# e.g. sfLibrary(raster)

# Define your 'parallel process' as a function
par_func <- function(i){
  
  # Print progress
  # This is a handy function to write out progress to a .txt file
  if(i %% 1000 == 0){
    write.table(paste("Simulation",i,"has begun at ",date(),sep=""),
                paste("/home/pywell/tomaug/Cluster_Hackathon/progress.txt",sep=""),
                append=TRUE,col.names=FALSE,row.names=FALSE,quote=FALSE)
  }

  y <- x + rnorm(1)
  
  return(y)

}

# Distribute the simulations, automatically allows for load balancing
r <- sfClusterApplyLB(1:100000, par_func)

# The returned object is a list of whatever is returned by par_fun, in this case one number a time
# but this could easily be dataframes, models, graphs.... any r object can be put in a list

r <- unlist(r) #here we use unlist to convert out list to a vector (this won't work with more complex objects)
write.table(r,paste("/home/pywell/tomaug/Cluster_Hackathon/test_output.txt",sep=""),append=TRUE,col.names=TRUE,row.names=FALSE)

# Stop snowfall connection
sfStop()
```


# Writing a job script for Cirrus
Here is an example job script that can be used to submit jobs to Cirrus, it can be written as a text file and should be saved as a .job file.  So it is distinguishable here I have inserted it as a chunk of r code, but it should be a text file:

```r
#!/bin/sh

# This example queue file is for R running parallel on 1 node.
# It uses 30 processors
#PBS -l nodes=30

# Queue choices are: longq, shortq, r630-longq, r630-shortq, vlongq
#PBS -q r630-longq

# Request 2 days of walltime
#PBS -l walltime=5:00:00:00

# Email address of user
#PBS -M my_email@ceh.ac.uk

# Choose the name of your job
#PBS -N name_of_job_to_run

# Sets mailing options:
#  a - send mail to user when job is aborted by batch system
#	b - send mail to user when job begins execution
#	e - send mail to user when job terminates
#PBS -m abe

# Change to directory where job was submitted
cd $PBS_O_WORKDIR

## Start Debug
# Show details, especially nodes.
# PBS_NODEFILE contains the names of assigned nodes
# The results of most of the following commands appear in the error file
echo "PBS Environment info:"
echo "     PBS_O_HOST: $PBS_O_HOST"
echo "     PBS_O_QUEUE: $PBS_O_QUEUE"
echo "     PBS_O_SYSTEM: $PBS_O_SYSTEM"
echo "     PBS_O_WORKDIR: $PBS_O_WORKDIR"
echo "     PBS_ENVIRONMENT: $PBS_ENVIRONMENT"
echo "     PBS_JOBID: $PBS_JOBID"
echo "     PBS_JOBNAME: $PBS_JOBNAME"
echo "     PBS_QUEUE: $PBS_QUEUE"
echo "     PBS_NODEFILE: $PBS_NODEFILE"
echo ""
## End Debug

# Load the correct modules 
module add shared torque maui R/3.1.2 openmpi/gcc/64
module add JAG
module add OpenBUGS

# List the modules you have loaded so you know what you are using
module list

# This line is optional and just prints out the date/time right before
# the job begins. It can be commented out if you choose.
echo "Job started at: `date '+%Y-%m-%d %T'`"

# Invoke R with mpiexec; and disable OpenMPIs openib byte transport layer 
# Use only 1 core for master process; Rmpi launches slaves on others
RUNDIR="$HOME/My_working_directory"
cd $RUNDIR
mpiexec -np 1 --hostfile $PBS_NODEFILE R CMD BATCH $RUNDIR/Your_R_script.r

# This line is optional and just prints out the date/time right after
#the job ends. It can be commented out if you choose.
echo "Job ended at: `date '+%Y-%m-%d %T'`"

```

Helpful additions to job script:
** #PBS -l mem=90gb ** request extra memory

** #PBS -l nodes=1:ppn=4 ** run in parallel across 4 processors

** #PBS -l nodes=node003.cm.cluster:ppn=4 ** request specific node

# Etiquette on Cirrus

Don't be a cluster hog... that is all.

## Booking time

There is a calendar in the outlook address book where time should be booked for using Cirrus.  However, no one ever does this.

# Submitting a job to Cirrus

To submit a job to Cirrus, use the qsub command in Putty followed by the name of the job script.  Make sure you are in the working directory where the job script can be found, if not, change to that directory:

cd Directory/project_dir
qsub job_script.job

# Useful tricks and tips

## Daisy-chaining JAGS models

When you run a normal Chain it will run all iterations in sequnce until the required number of iterations are complete. This might take a very long time to do and can crash after a number of iterations if the data object becomes too large. One way to address this is to run a daisy-chain. This is when you run a smaller number of interations, save the outputs and then restart the chain for another small number of interations. In this way you can breack up a run of 20,000 iterations into 4 x 5000 iteration chunks for example. This method might be particularly useful if your chains are crashing after a certain number of iterations or if your iterations take too long (ie hitting the walltime limit)

This first function controls the daisy chain. It feeds the results of one daisy into the next and decides once it has completed the required number of iterations

```r
# A function for running occupancy models in serial updates or ‘daisy chains’

# rdataFile - An R object containing a jags object, or the path to such
# an object (.rdata file containing an object called “out”).  This should
# be created by running a short run of your desired model (e.g. 100 iterations).
# total.it - The total number of iterations you want to do.
# outDir - The directory where the intermediate outputs will be saved.
# by.it - The length of each ‘daisy’ (‘by iterations’)
# n.thin - Thinning factor.
# quiet - Should progress be written to console.

daisyChain <- function(rdataFile, total.t = 1000, outDir = getwd(), 
		by.it = 100, n.thin = 3, quiet = TRUE){

tot <- 0

# This while statement could be changed to assess some other
# parameter such as Rhat

while(tot < total.it){

chain_out <- daisy(rdataFile = rdataFile, outDir = outDir, 
		n.iter = by.it, n.thin = n.thin,
		total.it = total.it, quiet = TRUE)

tot <- chain_out$tot.it
rdataFile <- chain_out$out

}

return(chain_out$out)

}
```

The Second function controls the individual daisy sections

```r

daisy <- function(rdataFile, outDir = getwd(),
                  n.iter = 100, n.thin = 3,
                  total.it, quiet = TRUE){
  
  if(is.character(rdataFile)){
    load(file = rdataFile) #out
    obj <- FALSE
  } else { #its an object
    out <- rdataFile
    if('filename' %in% names(out)){
      rdataFile <- out$filename  
   } else { # make up a name
   	   rdataFile <- paste0(paste(out$SPP_NAME,
                                gsub('.txt$', '', tolower(basename(out$model.file))),
                                sep = '_'),
                          '.rdata')
      	rdataFile <- file.path(outDir, rdataFile)
   }
    
    obj <- TRUE


  }
  
  cat('Loaded', out$n.iter, 'iterations... ')
  
  if((out$n.iter + n.iter) > total.it) n.iter <- total.it - out$n.iter
  
  # didn't work before this module is loaded - sparta versions include deviance which needs this
  load.module("dic")
  
  # If we have loaded the file we need to recompile it.
  if(!obj){
    if(quiet){
      cat('compiling... ')
      invisible(capture.output(R2jags:::recompile.rjags(out, progress.bar = 'none')))
    } else {
      R2jags:::recompile.rjags(out)
    }
  }
  
  new_out <- R2jags:::update.rjags(out,
                                   n.iter = n.iter,
                                   n.thin = n.thin)
  
  new_out$SPP_NAME <- out$SPP_NAME
  new_out$min_year <- out$min_year
  new_out$max_year <- out$max_year
  
  out <- new_out
  
  cat('output', out$n.iter, '\n')
  
  # remove iterations count from file name
  rdataFile <- gsub('_it[0-9]+', '', rdataFile)
  
  out$filename <- gsub('.rdata$',
                       paste('_it', out$n.iter, '.rdata', sep = ''),
                       rdataFile)
  
  save(out, file = gsub('.rdata$',
                        paste('_it', out$n.iter, '.rdata', sep = ''),
                        rdataFile))
  return(list(out = out,
              tot.it = out$n.iter,
              filename = gsub('.rdata$',
                              paste('_it', out$n.iter, '.rdata', sep = ''),
                              rdataFile)))
}
```

## Parallelising across chains in JAGS

```r
# Define the function that will run an MCMC chain on each processor 
parallel_fun <- function(chain){
  # 8a. defining directory for each CPU
  dir.create(paste(wd,"/chain", chain,"_", cLength, sep=""))
  subfolder <- paste(wd, "/", "chain", chain, "_", cLength, sep="")
 
  # 8b. call JAGS
  jagsModel <- jags.model(file = paste(wd, "/", model_file, sep=""), data=Data, inits = inits.fn, n.chains = 1, n.adapt = 100)
 
  update(jagsModel, n.iter = n.update) # burn in
  samples <- coda.samples(jagsModel, variable.names = para.names, n.iter = n.iter, thin = 10)
  save(samples, file = paste(subfolder, "/chain", chain, ".Rdata", sep=""))
  # file.path also useful
}
```

## Helpful linux commands

**showq**      This will bring up a table showing the current jobs being run, idle jobs and jobs on hold.  It is a useful command to look at how busy the cluster is at that time.  This table also shows the walltime limit for each job, the date and time the job started running or the time it went in to the queue, job name and usernames are also shown to help you keep track of jobs.

**qstat**      This is similar to showq, it will bring up a table with information on each job including: job ID, name of the job, the user, the run time and which queue the job has been submitted to.  This could be useful to see which queues have space available.

**qstat -n**   This shows you which nodes are in use.

**qsub**       This command, followed by the name of the jobfile (e.g. qsub jobfile.job) will submit your job to the cluster.  Make sure that your directory is set to where this file can be found (see below).

**qdel**       This command can remove jobs from the cluster if you want to stop it before it is complete.  You follow this command with the job ID number (e.g. qdel 987654).

**cd**         This can be used to set the working directory at the start of a session or to return to the home directory.  Use cd followed by the directory name to set the directory (e.g. cd my_directory/).  If you start typing the name of the directory and then press tab it will complete this input for you.   To go back to your home directory just use cd alone.

**pwd**        This command shows you the current working directory.

**ls**         List all files and directories in the current working directory.

**man**        Typing this command followed by another brings up the manual pages for that command.  E.g. man qsub will show the manual pages for the qsub function.

**Other hints and tips:**

1. *up arrow* Using the up arrow on your keyboard will bring up previous commands you have used.  This can save you typing them out every time.


## Creating custom commands with .bashrc