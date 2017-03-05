## Logging into an Amazon Instance

As part of this project it will be essential to login to a running Amazon Machine Instance that contains the Qiime, Mothur, and/or dada2 software. Amazon instances are launched and used for a period of time after which they are usually "put to sleep" to save money. When they are rebooted they come up with a different IP address / DNS identifier so it is important to keep this in mind. Another page on this Wiki will discuss how to actually log in to the Amazon console and initiate, stop, or terminate instances. This page is more about logging in to one.

All the Amazon machine instances used in this example are running the Linux/Ubuntu operating system so some knowledge of the command line will be necessary. If you need an refresher on UNIX command line stuff then check out [this page](https://www.nixtutor.com/linux/all-the-best-linux-cheat-sheets/) which has links to some nice summaries. 

Generally Amazon machine instances have addressed of the form: **c2-34-207-90-172.compute-1.amazonaws.com**
For this project the userid will almost always be **ubuntu**. To login will also require a "key" which you will be given by whomever setup the instance. For the project we will try to keep the number of keys manageable. 