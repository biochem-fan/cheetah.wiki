This page describes HPC system at SACLA. The author is not a member of the facility.
Information here can be outdated (please let me know!).

## Job system

The computing system is managed by TORQUE/Maui. Although some commands
resemble those of SGE (UGE) and LSF (used at LCLS), the syntax may be different.
Study the online manual (man qsub) for details.

You can submit and check status of jobs from fep, smp or hpc01-smp03.

## Checking the status

You can check the status of jobs by

    qstat    # status of your jobs
    showq    # status of all jobs
    showq -q # status of queues

## Submitting a job

To submit a job, you use the "qsub" command. Typical usages are:

    qsub job.sh                   # submit a job that uses one core
    qsub job.sh -l nodes=1:ppn=12 # submit a job that occupies 12 cores in a node
    qsub job.sh -d path           # set the current directory to be "path"
    qsub -I -l nodes=1:ppn=12     # start an interactive shell occupying a node (12 cores)

## Queues

When you run qsub without the -q option, your job is submitted to
the "serial" queue, which consists of 32 worker nodes. You can submit 
many jobs but at most 16 of your jobs run simultaneously, even when no jobs
have been submitted by other users.

Each job has a time limit of 24 hours, after which the job will be killed.

Each node has 24 GB of RAM. Be careful not to overflow the memory.
If you run out of memory, the worker node might crash and you have to
ask IT staff to manually restart the node.

## Fat memory node

If you need more memory, you can use the "smp" queue (-q smp). This queue
has only one node but you can use up to 32 cores and 1 TB of RAM.

During your beamtime, you can also use hpc01-smp03.hpc.spring8.or.jp.
It also has 32 cores and 512 GB of RAM. This node is not managed by the
job system. Just ssh to it. This machine is not available from VPN.

## Parallel queues

There are also parallel queues called psmall, pmedium and plarge.
They differ in the number of maximum nodes you can get. Some of them
can be disabled when nodes are allocated to the priority queue (see below).

    qsub -q psmall -l nodes=12:ppn=12 job.sh

This reserves 12 x 12 = 144 cores in 12 nodes. The script runs in one
of the nodes. From the script, you can get the list of allocated nodes
by $PBS_NODEFILE. It is your responsibility to divide your tasks and 
launch subprocesses in each node (using GNU parallel or ssh).

## Priority queue

You can apply for a priority queue (up to 32 nodes) during the beamtime.
To apply, ask your SACLA local contact person at least 10 days 
**BEFORE** your experiment.