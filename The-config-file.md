This is the default config file. You can edit this values. Remember that this files is a python file and it is loaded when you run the script, so see the syntax.  

**originlocation** = *'/home/user/Pictures/originlocation'*  #  Path from where retrieve new images.  

**destination** = *'/home/user/Pictures/destlocation'*  # 'Path to where you want to store your photos'  

**renamemovies** = *True*  # This option adds a creation date in movies file-names (wich doesn't have Exif Metadata)  

**renamephotos** = *True*  # This option adds a creation date in media file-names (useful if you want to modify them)  

**eventminpictures** = 8  # Minimum number of pictures to assign a day-event

**gap** = 60\*60\*5  # Number of seconds between shots to be considered both pictures to the same event.

**copymode** =* 'm'*  #  'c' for copy or 'm' to move new files
considerdestinationitems = True  # Consider destination items in order to group media files in events.

**moveexistentfiles** = *True*  # True / False ...... True for move/reagroup or False to keep existent files at its place (Do nothing).  

**ignoreTrash** = *True*  # True / False .... Ignore paths starting with '.Trash'

**preservealbums** = *True*  #  True / False  .... Do not include in fileScanning albums. An album is defined by a path that ends in _  pex.  /2015/2015 my album to preserve_/items.png 

**forceassignfromfilename** = **False**  # True / False   .... Force assign from a date found from filename if any. (This allows to override EXIF assignation if it is found).

**cleaning** = *True*  # True / False .....  Cleans empty folders (only folders that had contained photos)

**latestmediagap** = 6\*30\*24\*60\*60  # Seconds from 'now' to consider that item is one of the lattest media. You can override interact with this media.

**donotmovelastmedia** = *False*  # True / False ..... True means that the new lattest media will not be moved from its place.

**filterboost** = True  # *True* / False .......  True means that only consider destination folders that contains in its paths one of the years that have been retrieved from origin files. So it boost destination media scanning by filtering it.

**storefilemetadata** = *True*  # True means that guesed date of creation will be stored in the file-archive as EXIF metadata.  

**convert** = *True*  # True / False ......  Try to convert image formats in JPG
