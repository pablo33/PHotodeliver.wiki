This is the default config file. You can edit this values. Remember that this files is a python file and it is loaded when you run the script, so see the syntax.  

**originlocation** = *'/home/user/Pictures/originlocation'*  #  Path from where retrieve new images. Yes, I said new, because one of the philosofy of the script is to move files from one place to another.  

**destination** = *'/home/user/Pictures/destlocation'*  # 'Path where you want to store your photos to'. This path is going to be the final path to where the files goes. On the process files already stored in this place are having in mind and it also counts to group pictures on events.

**renamemovies** = *True*  # This option adds a creation date in movies file-names (wich doesn't have Exif Metadata)  

**renamephotos** = *True*  # This option adds a creation date in media file-names (useful if you want to modify them with some software and you end loosing the exif metadata)  

**eventminpictures** = 8  # Minimum number of pictures to assign a day-event. The script does not group the files in months, in fact it groups in events. An event is defined as a group of shoots that have been shooted closely in time. You can define how much time is considered (gap option).  

**gap** = 60\*60\*5  # Number of seconds between shots to be considered both pictures to the same event.  

**copymode** =* 'm'*  #  'c' for copy or 'm' to move new files . Ok, so you already know that this script moves the files from one place to another, you can set 'c' to copy this files and test if everything goes ok.  ;-)

**considerdestinationitems** = *True*  # Consider destination items in order to group media files in events. This option keeps in mind to consider existent photos in order to group them as events or not.

**moveexistentfiles** = *True*  # True / False ...... True for move/reagroup or False to keep existent files at its place (Do nothing).  

**ignoreTrash** = *True*  # True / False .... Ignore paths starting with '.Trash'

**preservealbums** = *True*  #  True / False  .... Do not include in fileScanning albums. An album is defined by a path that ends in _  pex.  "../2015/2015 my album to preserve_/items.png" 

**forceassignfromfilename** = **False**  # True / False   .... Force assign from a date found from filename if any. This allows to override EXIF assignation if it is found and redefine the exif metadata with the date found on the filename (if any).

**cleaning** = *True*  # True / False .....  Cleans empty folders (only folders that had contained photos). Otherwise many folders will get empty, so this script is intended to move files.

**latestmediagap** = 6\*30\*24\*60\*60  # Seconds from 'now' to consider that item is one of the lattest media. You can override interact with this media. 

**donotmovelastmedia** = *False*  # True / False ..... True means that the new lattest media will not be moved from its place.

**filterboost** = True  # *True* / False .......  True means that only consider destination folders that contains in its paths one of the years that have been retrieved from origin files. So it boost destination media scanning by filtering it. Useful if your destination library have lots of pictures. The script is limited to handle a certain number of pictures (limited by python and the way that this script is coded).

**storefilemetadata** = *True*  # True means that guesed date of creation will be stored in the file-archive as EXIF metadata.  

**convert** = *True*  # True / False ......  Try to convert image formats in JPG
