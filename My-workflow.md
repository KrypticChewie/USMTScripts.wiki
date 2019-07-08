When I use the USMT (User State Migration Tool) I tend to follow the same workflow over and over.  The scripts mostly follow this.  That's why I felt I should describe my workflow here so the script logic might make more sense.

# My USMT use
When I'm using the USMT it is almost exclusively for a user getting a new machine and needs to have their files and settings transferred from the old machine to the new machine.  Very rarely, a machine that multiple users use will need to be replaced

# Folder Structure
I have a folder in the root folder of my flash drive called USMT10 that has all the USMT folders.  There is a Logs folder in the root folder as well.  This folder has two subfolders called Scans and Loads.  All the logs from scans go in the Scans folder and all logs for loads go in the Loads folder.  In the root folder, there is also a Data folder.  This folder contains subfolders that each represent a single scan store.
There is also a USMT80 folder in the root.  This is the USMT from Windows 8.  I use this for Windows XP as the USMT from Windows 10 does not support Windows XP.

# Scanning
When I'm scanning a machine I will usually do it only for the user in question. I may scan all users if that is required.  If I am scanning for a particular user I will use that username for the log file and the folder name created for the store.  If it is for multiple users I will choose the username of the person I personally associate with the machine for the log file and store file names.  If it is for all users I will use the machine name for the log file and store file names.  I use the supplied XML files for scanning all apps and docs, migdocs.xml and migapp.xml.

# Loading
When I'm loading a scan onto a machine I will use the username that was used for the scan to access the correct store as well as for the name of the log file created for the load operation.  The decision of whether to transfer for one user or all users is made at the scanning stage.  At the loading stage, all users are loaded.  If only one user was scanned then only this user can be loaded.  The same XML files are used for the load, migdocs.xml and migapp.xml.