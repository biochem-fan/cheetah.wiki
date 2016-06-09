So far, we discussed the offline analysis. Images become available for the analysis
only after the run has completed. This imposes latency of more than 3 minutes
(5150 images in a run at 30 Hz + processing time). For beam alignment and saturation
monitoring, a realtime (online) pipeline has been developed. Here, we discuss how to use
the online pipeline.

# Starting the analysis server

The online version of Cheetah must be executed on the online analysis
server, which is a dedicated node similar to fast feedback (FFB) nodes at LCLS.

First, connect to the online analysis server. This node is available from
the beam line computers only (not from VPN).

```bash
ssh bl3user@xu-bl3-anapc01 # no password needed
```

Go to `/xdaq/work/bl3user/` and make a folder for your experiment by copying templates.
Note that /xdaq is writable only from the online analysis server.

```bash
cd /xdaq/work/bl3user/
mkdir yourname
cp /xdaq/work/bl3user/online-cheetah-template yourname/beamtime-2016A
cd yourname/beamtime-2016A
```

**FIXME** /xdaq/work/bl3user/online-cheetah-template is not available yet.

Edit the following line in the `sacla-photon-online.ini` to match the photon energy (eV) for
your experiment.

```bash
defaultphotonenergyev=7000
```

Note that this line is used only by the online version of Cheetah. The offline version gets
this information from the SyncDAQ DB.

Execute Cheetah and leave the terminal open.

```bash
sh run-cheetah.sh
```
(Press Ctrl-C to stop)

# Starting the monitor

Open another terminal window in the beam line computer and  
connect to hpc01-smp03.

```bash
ssh -Y yourname@hpc01-smp03.hpc.spring8.or.jp
```

Go to the online analysis directory and launch `online-plotter`.

```bash
cd /xdaq/work/bl3user/yourname/beamtime-2016A
source ~sacla_sfx_app/setup.sh
online-plotter &
```
![Screen shot of online_plotter](images/OnlinePlotter-tutorial.png)

Red dots and blue dots indicate the number of spots and saturated spots in an image, respectively.
The blue line indicates the hit rage (running average).
