This page introduces how to build the enviornment of Hadoop in Ubuntu14.04.   
_(note that: you don't need to download hadoop separately if you will build Spark later, since all versions of Spark have packages with **pre-built hadoop**)_

# Version info
Hadoop: 2.7  
Ubuntu: 14.04  
Vitual Machine Software: VMware Fusion 8.5.8  
OS: Mac OS Sierra  

# Steps
## Step 1: Install Ubuntu 14.04
Using VMware Fusion to build 3 vitual machines, which are used for 1 master and 2 slaves in our cluster.  
I use Ubuntu 14.04 with GUI to be my master node OS(easier to transmit files between Mac OS and the whole cluster), and Ubuntu 14.04 Server (no GUI) to be my slave nodes OS.  

![](https://github.com/DeepinSC/HPSS/blob/master/screenshots/master.png)  

![](https://github.com/DeepinSC/HPSS/blob/master/screenshots/slave1.png)  

![](https://github.com/DeepinSC/HPSS/blob/master/screenshots/slave2.png)  

**Notice** that all the setting of vitual machines are default except for master, which has 2Gb memory instead of default 1Gb, since the Ubuntu GUI consumes more memory than server.

# References   
> http://dblab.xmu.edu.cn/blog/install-hadoop/ ;  
> http://spark.apache.org/

test