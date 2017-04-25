Compiling is broken down in the following:
1. Download and install Lumberyard.  
Go to https://aws.amazon.com/lumberyard/ and download the latest version of lumberyard.  
Open Diva developers will strive to make sure that it will compile to the latest version of lumberyard.  
After downloading it, install it to an easily accessible path, e.g. "C:\Amazon" and install all the sdk's it requires, including the FFMpeg sdk and libav sdk (for the video playback gem).

2. Checkout branch.  
Once lumberyard is installed, go into [ly version]/dev/Code and create a folder called "OpenDiva".  
From here, checkout one of the following branches: release, beta, dev.  
Release is stable versions with little to no bugs.  
Beta is testing of new versions of Open Diva that may have a lot of bugs and will have new features to be tested.  
Dev is the up to date branch that would contain a lot of bugs but generally will have new features.  

3. Checkout data files.  
After checking out the specific branch you want, you need to checkout the data files.  
They are in the "data_files" branch and must reside in [ly version]/dev/OpenDiva.  
The data file branch sets up folder structure for assets and does initial configuration.  

4. Set Open Diva as default project.  
After downloading both the branch and data files, Open Diva must be set as the default project to compile.  
To do this, open up the Project Configurator, click on OpenDiva and click on the "Set as default" blue button in the top right corner of the Configurator.

5. Compile.  
Finally to compile, follow the normal lumberyard procedure like you would to compile any other program.  
First you would run "lmbr_waf.bat configure" then use either Visual Studio to deal with compiling or go through command line with lmbr_waf which when run with the "--help" flag will show you what to do.  


Folder structure should look like this:  
[ly version]  
-dev  
--Code  
---OpenDiva  
--OpenDiva  