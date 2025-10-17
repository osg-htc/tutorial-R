---
ospool:
    path: software_examples/r/tutorial-R/README.md
---

# Run R scripts on the OSPool

This tutorial describes how to run a simple R script on the OSPool. We'll first run the program locally as a test.  After that we'll create a submit file, submit it to the OSPool using an OSPool Access Point, and look at the results when the jobs finish.

## Set Up Directory and R Script

First we'll need to create a working directory with our materials. You can either 

1. run `$ git clone https://github.com/OSGConnect/tutorial-R` to download the materials, OR create them yourself by
1. typing the following:
		$ mkdir tutorial-R; cd tutorial-R

Let's create a small script to use as a test example. Create the file `hello_world.R` using a text editor like nano or vim that contains the following:

	#!/usr/bin/env Rscript
	
	print("Hello World!")

The header `#!/usr/bin/env Rscript` indicates that if this script is run on its 
own, it needs to be executed using the R language (instead of Python, or bash, for example). 

We will run one more command that makes the script *executable*, meaning that it 
can be run directly from the command line: 

	$ chmod +x hello_world.R

## Access R on the Access Point

R is run using containers on the OSPool. To test it out on the Access Point, we can run: 

	$ apptainer shell \
       /cvmfs/singularity.opensciencegrid.org/opensciencegrid/osgvo-r:3.5.0

> ### Other Supported R Versions
> 
> To see a list of all containers containing R, look at the 
> list of [OSPool Supported Containers]()

The previous command sometimes takes a minute or so to start. Once it starts, you 
should see the following prompt: 

	Singularity :~/tutorial-R>  

Now, we can try to run R by typing `R` in our terminal: 

	Singularity :~/tutorial-R>  R
	
	R version 3.5.1 (2018-07-02) -- "Feather Spray"
	Copyright (C) 2018 The R Foundation for Statistical Computing
	Platform: x86_64-pc-linux-gnu (64-bit)

	R is free software and comes with ABSOLUTELY NO WARRANTY.
	You are welcome to redistribute it under certain conditions.
	Type 'license()' or 'licence()' for distribution details.

	  Natural language support but running in an English locale

	R is a collaborative project with many contributors.
	Type 'contributors()' for more information and
	'citation()' on how to cite R or R packages in publications.

	Type 'demo()' for some demos, 'help()' for on-line help, or
	'help.start()' for an HTML browser interface to help.
	Type 'q()' to quit R.

	> 

You can quit out with `q()`. 

	> q()
	Save workspace image? [y/n/c]: n
	Singularity :~/tutorial-R>

Great! R works. We'll leave the container running for the next step. See below 
on how to exit from the container. 

## Test an R Script

To run the R script we created [earlier](#set-up-directory-and-r-script), we just need to execute it like so: 

	Singularity :~/tutorial-R> ./hello_world.R

If this works, we will have `[1] "Hello World!"` printed to our terminal. Once we have this output, we'll exit the container for now with `exit`: 

	Singularity :~/tutorial-R>  exit
	$ 

## Build the HTCondor Job

Let's build a HTCondor submit file to run our script. Using a text editor, create a file called `R.submit` with the following text inside it:

	container_image = /cvmfs/singularity.opensciencegrid.org/opensciencegrid/osgvo-r:3.5.0
	executable		  = hello_world.R
	# arguments

	log    = R.log.$(Cluster).$(Process)
	error  = R.err.$(Cluster).$(Process)
	output = R.out.$(Cluster).$(Process)

	+JobDurationCategory = "Medium"

	request_cpus   = 1
	request_memory = 1GB
	request_disk   = 1GB

	queue 1

The path you put in the `container_image` option should match whatever you used 
to test R above. We list the R script as the executable. 

The `R.submit` file may have included a few lines that you are unfamiliar with.  For example, `$(Cluster)` and `$(Process)` are variables that will be replaced with the job's cluster and process numbers - these are automatically assigned by.  This is useful when you have many jobs submitted in the same file.  Any output and errors will be placed in a separate file for each job.

## Submit and View Output

Finally, submit the job!

	$ condor_submit R.submit
	Submitting job(s).
	1 job(s) submitted to cluster 3796250.
	$ condor_q alice
	-- Schedd: ap40.uw.osg-htc.org: <192.170.227.22:9618?... @ 04/13/23 09:51:04
	OWNER      BATCH_NAME     SUBMITTED   DONE   RUN    IDLE  TOTAL JOB_IDS
	alice	   ID: 3796250   4/13 09:50      _      _      1      1 3796250.0
	...

You can follow the status of your job cluster with the `condor_watch_q` command, which shows `condor_q` output that refreshes each 5 seconds.  Press `control-C` to stop watching.

Since our jobs prints to standard out, we can check the output files. Let's see what one looks like:

	$ cat R.out.3796250.0
	[1] "Hello World!"
# Use R Packages in your R Jobs

Often we may need to add R external libraries that are not part of 
the base R installation.
This tutorial describes how to create custom R libraries for use in jobs 
on the OSPool.

## Background

The material in this tutorial builds upon the 
[Run R Scripts on the OSPool](https://portal.osg-htc.org/documentation/software_examples/r/tutorial-R/) 
tutorial. If you are not already familiar with how to run R jobs on 
the OSPool, please see that tutorial first for a general introduction. 

## Setup Directory and R Script

First we'll need to create a working directory, you can either run 
`$ git clone https://github.com/OSGConnect/tutorial-R-addlib` or type the following:

	$ mkdir tutorial-R-addlib
	$ cd tutorial-R-addlib

Similar to the general R tutorial, we will create a script to use as a test 
example. If you did not clone the tutorial, create a script called 
`hello_world.R` that contains the following:
	
	#!/usr/bin/env Rscript

	library(cowsay)

	say("Hello World!", "cow")

We will run one more command that makes the script *executable*, meaning that it 
can be run directly from the command line: 

	$ chmod +x hello_world.R

## Create a Custom Container with R Packages

Using the same container that we used for the general R tutorial, we will 
add the package we want to use (in this case, the `cowsay` package) to create 
a *new* container that we can use for our jobs. 

The new container will be generated from a "definition" file. If it isn't already 
present, create a file called `cowsay.def` that has the following lines: 

	Bootstrap: docker
	From: opensciencegrid/osgvo-r:3.5.0

	%post
		R -e "install.packages('cowsay', dependencies=TRUE, repos='http://cran.rstudio.com/')"

This file basically says that we want to start with one of the existing OSPool R 
containers and add the `cowsay` package from CRAN. 

To create the new container, set the following variables: 

	$ export TMPDIR=$HOME
	$ export APPTAINER_CACHE_DIR=$HOME

And then run this command: 

	apptainer build cowsay-test.sif cowsay.def

It may take 5-10 minutes to run. Once complete, if you run `ls`, you should see a 
file in your current directory called `cowsay-test.sif`. This is the new container. 

> Building containers can be a new skill and slightly different for different 
> packages! We recommend looking at our container guides and container training 
> materials to learn more -- these are both linked from our main guides page. 
> There are also some additional tips at the end of this tutorial on building 
> containers with R packages. 

## Test Custom Container and R Script

Start the container you created by running: 

	$ apptainer shell cowsay-test.sif

Now we can test our R script: 

	Singularity :~/tutorial-R-addlib> ./hello_world.R

If this works, we will have a message with a cow printed to our terminal. Once we have this output, we'll exit the container for now with `exit`: 

	Singularity :~/tutorial-R-addlib>  exit
	$ 

##  Build the HTCondor Job

For this job, we want to use the custom container we just created. For 
efficiency,  it is best to transfer this to the job using the [OSDF](). 
If you want to use the container you just built, copy it to the appropriate 
directory listed here, based on which Access Point you are using. 

Our submit file, `R.submit` should then look like this: 

	container_image = osdf://osgconnect/public/osg/tutorial-R-addlib/cowsay-test.sif
	executable        = hello_world.R
	# arguments

	log    = R.log.$(Cluster).$(Process)
	error  = R.err.$(Cluster).$(Process)
	output = R.out.$(Cluster).$(Process)

	+JobDurationCategory = "Medium"

	request_cpus   = 1
	request_memory = 1GB
	request_disk   = 1GB

	queue 1

Change the `osdf://` link in the submit file to be right for YOUR Access Point and 
username, if you are using your own container file. 

> **Reminder:** Files placed in the OSDF can be copied to other data spaces ("caches") 
> where they are NOT UPDATED. If you make a new container to use with your jobs, 
> make sure to give it a different name or put it at a different path than the 
> previous container. You will not be able to replace the exact path of the existing 
> container. 

## Submit Jobs and Review Output

Now we are ready to submit the job:

    $ condor_submit R.submit

and check the job status:

    $ condor_q

Once the job finished running, check the output file as before. They should look like this:

	$ cat R.out.0000.0
	 ----- 
	Hello World! 
	 ------ 
		\   ^__^ 
		 \  (oo)\ ________ 
			(__)\         )\ /\ 
				 ||------w|
				 ||      ||


## Tips for Building Containers with R Packages

There is a lot of variety in how to build custom containers! The two main decisions
you need to make are a) what to use as your "base" or starting container and what 
packages to install. 

There is a useful overview of building containers from our container training, 
linked on our [training page](https://portal.osg-htc.org/documentation/support_and_training/training/osgusertraining/).

### Base Containers

In this guide we used one of the existing OSPool R containers. You 
can see the other versions of R that we support on our list of [OSPool Supported Containers]()

Another good option for a base container are the "rocker" Docker containers: 
[Rocker on DockerHub](https://hub.docker.com/u/rocker)

To use a different container as the base container, you just change the top of 
the definition file. So to use the [rocker tidyverse container](https://hub.docker.com/r/rocker/tidyverse) as my starting point, I would 
have a definition file header like this:

	Bootstrap: docker
	From: rocker/tidyverse:4.1.3

When using containers from DockerHub, it's a good idea to pick a version (look at 
the "Tags" tab for options). Above, this container would be version `4.1.3` of R. 

### Installing Packages

The sample definition file from this tutorial installed one package. If you have 
multiple packages, you can change the "install.packages" command to install 
multiple packages: 

	%post
 	  R -e "install.packages(c('cowsay','here'), dependencies=TRUE, repos='http://cran.rstudio.com/')"

*If your base container is one of the "rocker" containers*, you can use a different
tool to install packages that looks like this: 

	%post
 	  install2.r cowsay

or for multiple packages: 

	%post
 	  install2.r cowsay here

Remember, you only need to install packages that aren't already in the container. If 
you start with the tidyverse container, you don't need to install `ggplot2` or `dplyr` - 
t

## Related Guides for Running R Code

 - [Use Custom Libraries with R](https://portal.osg-htc.org/documentation/software_examples/r/tutorial-R-addlibSNA/)
 - [Scale Up your R jobs](https://portal.osg-htc.org/documentation/software_examples/r/tutorial-ScalingUp-R/)

