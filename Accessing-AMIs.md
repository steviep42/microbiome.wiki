## Logging into an Amazon Instance

As part of this project it will be essential to login to a running Amazon Machine Instance that contains the Qiime, Mothur, and/or dada2 software. Amazon instances are launched and used for a period of time after which they are usually "put to sleep" to save money. When they are rebooted they come up with a different IP address / DNS identifier so it is important to keep this in mind. Another page on this Wiki will discuss how to actually log in to the Amazon console and initiate, stop, or terminate instances. This page is more about logging in to one.

## Get familiar with UNIX

All the Amazon machine instances used in this example are running the Linux/Ubuntu operating system so some knowledge of the command line will be necessary. The Apple Computers that have been purchased for the project also have a native installation of UNIX though it's not Ubuntu. That's okay. It's close enough. If you need a refresher on UNIX command line stuff then check out [this page](https://www.nixtutor.com/linux/all-the-best-linux-cheat-sheets/) which has links to some nice summaries. Generally Amazon machine instances have addressed of the form: **c2-34-207-90-172.compute-1.amazonaws.com** For this project the userid will almost always be **ubuntu**. 

## Getting the right key

To login will also require a "key" which you will be given by whomever setup the instance. For the project we will try to keep the number of keys manageable. If you have a key then launch the Terminal application. You can search for the Terminal App if it is not on your Dock. You should probably put it on your Dock since you will be using it frequently. Let's assume that the key is called **hertz.cer** and you have been emailed a copy of it. Download it to your home folder. Then do the following within the Terminal command window. 

     $ cp ~/hertz.cer ~/.ssh
     $ chmod 400 ~/.ssh/hertz.cer

     # Next ssh into the Amazon server. As mentioned previously 
     # this address might change over time

     $ ssh -i ~/.ssh/hertz.cer ubuntu@ec2-34-207-90-172.compute-1.amazonaws.com

     Welcome to Ubuntu 16.04.2 LTS (GNU/Linux 4.4.0-64-generic x86_64)

     * Documentation:  https://help.ubuntu.com
     * Management:     https://landscape.canonical.com
     * Support:        https://ubuntu.com/advantage

     Get cloud support with Ubuntu Advantage Cloud Guest:
     http://www.ubuntu.com/business/services/cloud

     10 packages can be updated.
     0 updates are security updates.
     Last login: Thu Mar  2 19:35:54 2017 from 170.140.104.22

     ubuntu@ip-172-31-51-225:~$ pwd
     $ 

Okay so this procedure gets you in to the Amazon instance where you can run things like Qiime, R, etc. Note that the address of the instance might change so you will have to replace the address with whatever the new address is but you will be given this information. 

## Copying files to the instance

There are a couple of ways to do this: 1) Using the command line which I will cover in detail here and 2) Using a GUI called [CyberDuck](https://cyberduck.io/?l=en) which can be downloaded and configured to use with any remote UNIX host. This might be useful if you aren't so familiar with the command line although you probably need to become familiar with it since Qiime is essentially a command line tool. 

### Using the Command Line:

Here let's assume we have a folder called "MYSEQFILES" contained within your home folder on your Apple computer. You want to transfer this up to the Amazon instance for use with the dada2 package in R. Fire up the Terminal application on your Mac and do something like the following. We'll use the same instance name from above.

    # Make sure you are in your home folder

    $ cd ~
    $ scp -ri ~/.ssh/hertz.cer -r ~/MYSEQFILES ubuntu@ec2-34-207-90-172.compute-1.amazonaws.com:/home/ubuntu

This sends up all the files one by one to the Amazon instance. Depending on the size of the files it could take several minutes. You should probably do this on campus instead of using your own network at home as NGS files are pretty big. 

### Using CyberDuck

CyberDuck is a free application that let's you use a GUI (Graphical User Interface) to drag and drop files up to an Amazon Machine Instance or, more generally, any remote server that understands the SSH protocol. First [download it](https://cyberduck.io/?l=en) and then start it up. We are using Apples for this project so make sure you get the image for Apple.  

Once you start it up use the Cyberduck menus and go to **File -> New Browser -> Open Connection**. You will be prompted to enter the login information as follows. Make sure you use the drop down menu to select **SFTP / SSH**

[[https://github.com/steviep42/microbiome/blob/master/images/cyber_duck.png]]

Hit the **Connect** button and you will see a window like that below which shows you the directory structure associated with the /home/ubuntu folder on the remote instance. You may now drag files and folders onto this window to do the transfer. Note that this isn't necessarily faster or slower than using the command line but it might be more convenient. From the **Bookmark** menu make sure you click **New Bookmark** to save this configuration for future use.

[[https://github.com/steviep42/microbiome/blob/master/images/cyber_duck_2.png]]
