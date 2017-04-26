[Qiime 2](https://docs.qiime2.org/2017.2/) is one of the primary analysis tools for this project - at least for now. The developers have specifically encouraged use of [Qiime 2](https://docs.qiime2.org/2017.2/) where possible and they have [Virtualbox ](https://www.virtualbox.org/wiki/Downloads) instances available for execution on Apple computers. There are also Amazon AMIs for use with larger data sets. For now let's look at using the Apple OSX Virtualbox instances. 

**First** [Download](https://www.virtualbox.org/wiki/Downloads) the most recent virtualbox version for OSX. Virtualbox is a tool that allows one to spin up other operating systems on a computer. In this scenario your Apple/Mac is the "host" operating system that, courtesy of virtualbox, can provide space for other operating systems such as Linux, Windows, or customized operating systems with built-in applications - such is the case with the Qiime 2 Virtualbox instance.

**Second** Once you have downloaded the OSX Virtualbox client then find the download location. This depends on how you have your browser configured. Double click the resulting .DMG file and once that is open then double click the .pkg icon which should launch the installer. In my case the process got stuck trying to verify the .DMG image which is evidently a known problem with slightly older versions of OSX. For newer Macs this should not be the case although I can't be sure. 

**Third** Download the [Qiime 2 Virtualbox Virtual Machine](https://docs.qiime2.org/2017.2/install/virtual/virtualbox/). It might take a while since it's roughly 3 GB compressed. Once downloaded you can then follow the instructions [here](https://docs.qiime2.org/2017.2/install/virtual/virtualbox/) starting with Step 4. It's better just to point to these detailed instructions than it is to try to reproduce them here. 

**Fourth** Once you have imported the .ovf file mentioned in the instructions you can startup (Power on) the Qiime 2 virtual machine within Virtual Box. This will boot an Ubuntu instance that contains all the necessary components in support of Qiime. The login is qiime2 as is the password. This will use the network card of your computer to access the internet so you can download files and execute the Qiime tutorials or do new work. 

**Fifth** Well I had some trouble getting the shared folder set up. See what you want to do is have a folder on your Mac that the Qiime2 virtualbox instance can also see. Strictly speaking this is optional since you can download all the files you need directly from the Qiime2 instance but if you ever wanted to move data back and forth between the virtual instance and your Mac then you need to setup the sharing. This [web page](http://askubuntu.com/questions/456400/why-cant-i-access-a-shared-folder-from-within-my-virtualbox-machine) provided some specific guidance. Basically do this:

* Start your VM
* (From the Virtualbox menu go to Devices > Insert Guest Additions CD image...
* This should provoke a dialogue that asks you if you want to install the extensions. Say yes
* You will be prompted for the qiime2 password
* The extensions will be installed
* If you have setup shared folders previously then they will appear
* If not then go to the Virtualbox menu > Machine Settings > Shared Folders

