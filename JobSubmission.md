# Jobsubmission

## Introduction
In this document, we define the different the different type of jobs supported by ChRIS and a brief overview of the runner architecture.

## Overview

![](https://docs.google.com/drawings/d/11GvB-1cUABuFHq9gEAG1oAq9IqtL8L-ZMkduwZEnUdU/pub?w=960&h=720)
[Modify figure here](https://docs.google.com/a/babymri.org/drawings/d/11GvB-1cUABuFHq9gEAG1oAq9IqtL8L-ZMkduwZEnUdU/edit)

## Job types

### Local
***
#### what
runs on the chris server as chris
#### why
if a plugins needs to access special files or needs special permissions. For instance chris_push runs as chris because it has to ssh to remote chris instances as chris. Pacs_pull runs as chris because it needs to be able to access the config.inc.php file.
#### definition
in the configuration file (CHRIS_RUN_AS_CHRIS_LOCAL)
#### specs
* need to run in LOCAL_TMP directory so chris can change permissions
* NO need of chrisInput directory
* curl to update feed status
* chmod after completion to give feed back to user
* 2 copy operations

### Immediate
***
#### what
runs in the chris server as the user
#### why
sometimes we want something to be fast and just run. For instance the file browser plugin, it just creates a link. We do not want that to stay in the queue of the scheduler for 30mn.
#### definition
in the plugin (plugin.status = 100)
#### specs
* NO need to run in LOCAL_TMP
* NO need of chrisInput directory
* NO curl to update feed status
* NO chmod after completion
* 0 copy operations

### Separated
***
#### what
runs on a remote cluster which has access to shared FS
#### why
#### definition
in the configuration file (CLUSTER_SHARED_FS = FALSE)
#### specs
* need to run in CLUSTER_DIR directory as shared space not available
* need of chrisInput directory
* curl to update feed status
* NO chmod after completion
* 2 copy operations

### Shared
***
#### what
runs on a remote cluster which DOES NOT have access to shared FS
#### why
#### definition
in the configuration file (CLUSTER_SHARED_FS = TRUE)
#### specs
* NO need to run in CLUSTER_DIR
* NO need of chrisInput directory
* curl to update feed status
* NO chmod after completion
* 0 copy operations

## Runner

### Introduction

A runner always creates a chris.env and a chris.run file. It can also create a chris.anon if needed.

chris.run and chris.env are created where the specialized runner is expected to run. (/tmp. /SCRATCH/cubic/.., etc.)

A runner executes/schedules the chris.run in its runtime location.

![](https://docs.google.com/drawings/d/1Uci83M7WacaTsX7HHyoC6wLHypPn7eYpWxGSzt6c8LA/pub?w=960&h=720)
[Modify figure here](https://docs.google.com/a/babymri.org/drawings/d/1Uci83M7WacaTsX7HHyoC6wLHypPn7eYpWxGSzt6c8LA/edit)