This is the default config file that is generated for the first time you run the software. Remember that this files is a python file and it is loaded when you run the script, so see the syntax.  

**originlocations** = **'/home/user/Pictures/originlocation'**   #  Path from where retrieve new images. Yes, I said new, because one of the philosofy of the script is to move files from one place to another. You can introduce a single location or a list of multiple locations: ['/home/user/location1','/home/user/Dropbox/pictureinbox/','/media/user/MountedSDCard']  

**destlocation** = **'/home/user/Pictures/destlocation'**  # 'Path where you want to store your photos to'. This path is going to be the final path to where the files goes. On the process files already stored in this place are keeped in mind and it also counts to group pictures on events.

**renamemovies** = **True** # This option adds a creation date in movies file-names (wich doesn't have Exif Metadata)  

**renamephotos** = **True**  # This option adds a creation date in media file-names (useful if you want to modify them with some software and you end loosing the exif metadata, or simply to sort them by name.)  

**eventminpictures** = **8**  # Minimum number of pictures to assign a day-event. The script does not group the files in months, in fact it groups in events. An event is defined as a group of pictures that have been shooted closely in time. You can define how much time is considered (gap option).  

**gap** = **60\*60\*5**  # Number of seconds between shots to be considered both pictures to the same event.  

**copymode** =**'m'**  #  'c' for copy or 'm' to move files . Ok, so you already know that this script moves the files from one place to another, you can set 'c' to copy this files and test if everything goes ok.  ;-)

**considerdestinationitems** = **True**  # Consider destination items in order to group media files in events. This option keeps in mind to consider existent photos in order to regroup them as events or not.

**moveexistentfiles** = **True**  # True / False ...... True for move/regroup or False to keep existent files at its place (Do nothing). Usually you'll want to use this feature with considerdestinationitems.  

**ignoreTrash** = **True**  # True / False .... Ignore paths starting with '.Trash'

**preservealbums** = **True**  #  True / False  .... Do not include in fileScanning albums. An album is defined by a path that ends in _  pex.  "../2015/2015 my album to preserve_/items.png". This option is set as an exception for bypassing this folder.  

**forceassignfromfilename** = **False**  # True / False   .... Force assign a date found from filename (if any). This allows to override EXIF assignation if it is found and assign or redefine the exif metadata with the date found on the filename (if any).

**cleaning** = **True**  # True / False .....  Cleans empty folders (only folders that had contained photos). Otherwise many folders will get empty, so this script is intended to move files. Files with remaining files will not be deleted.

**storefilemetadata**  =  **True**   # True means that guessed date of creation will be stored into the file-archive as EXIF metadata.  

**convert** = **True**   # True / False ......  Try to convert image formats in JPG. Only **bmp**, **png** and **heic** images. You'll need to put the **tifig** executable at your ~./Photodeliver user directory and make sure you add permissions to execute the binary.

**centinelmode** = **False**   # True / False ......  True means that the routine keeps resident in memory, it loops every centinelsecondssleep. You'll want this for configure a Hot folder for Dropbox or for a SD-Card mounting point on the system.  

**centinelsecondssleep** = **300**  #  Number of seconds to sleep after doing an iteration.