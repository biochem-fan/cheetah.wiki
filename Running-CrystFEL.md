First of all, you **must** work in a compute node!
If you run indexamajig on fep, your connection will be closed.

Run qsub on fep to submit an interactive job.
The worker node has 12 cores and 24 GB RAM.

    qsub -I -v DISPLAY -l nodes=1:ppn=12

You can also use hcp01-smp03 on site. See [[SACLA HPC system]] for details.

To process this image in CrystFEL, you should use XXXXXX.geom.

    find . -name "run*.h5" > files.lst (to make file list)
    indexamajig -g 266702-0/266702.geom -i files.lst ....

TODO: more to follow.