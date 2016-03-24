# The philosophy
Script for automatic image's metadatation on .jpeg files stored in an pre-organized folder tree structure.
It moves files from one folder to another, sorting folders by date.

This script inserts the EXIF date-taken metadata on the image by selecting the most appropriate image's date.
  It reads own EXIF metadata, text that is involved in the path of the image, and the creation date of the file (STAT attribute of the filesystem). This data is retrieved and it is inserted as EXIF metadata.

# How to run this script
This is a python3 script made for linux.
You can run it by downloading it and running:
`$python3 PhotodeliverII.py`

The first time you run the script, it generates a config file in your home directory ~/.Photodeliver/Photodelivercfg.py  
You can also override the default options in this config file by using command line options.  
run this for command line help:  
`$ python3 PhotodeliverII.py  --help`

This script will generate a log file at the location from where it is run.  

# Why do I use this script?

1) I started to find a way to manage my photos. I find lots of hostings and software that reads the EXIF metadata to sort the photographs. But not all of my images had this data, I had lots of them without EXIF metadata, because the were taken by scanning old paper pictures or simply they were digital photos that were created by computer (screenshots, renders and the like) . This photos without an EXIF date-taken metadate, usually goes to the "no date" event.

Yes, I had lots of image photos in a tree structure. But fortunately, I used to sorting this folders in a structure like YEAR/year-month/photograph 001.jpg ....  or the like. So I had the picture’s date, but I had to insert it into the image.  

That's what this script does. It tries to obtain the most suitable date for the image and inserts it into the file as EXIF metadata. I the process, the files are moved from one place to another.

2) Sometimes I want a photo that someone has send me by whatsapp. Whatsapp image files does not contains EXIF metadata, but they have this pattern as filename "Wa YYYYMMDD.jpg".  
I use this script to retrieve the date from the filename and insert it into de image.  

3)  It was really easy to insert an approximate date on the filenames of my old scanned collection. After organize them and inform the date on the folders or filenames, I could easily insert these dates into the files as EXIF metadata and sort them on a new folder structure.