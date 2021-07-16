Information for using the Data.js response to find the urls to download all the pages:

The Data.js request seems to be done for all ebooks at the moment, it superseded the use of directly requesting the XML file.

# Obtaining the XML

![page-#HASH#.jpg](https://github.com/Captain-ALM/KerboodleBookRipper/raw/wiki/Untitled7.png)

Above shows an example of a non-predictable ending for a page, however the Data.js request contains all of the pages in order.
There are other types of non-predictable ending.

![Data.js](https://github.com/Captain-ALM/KerboodleBookRipper/raw/wiki/Untitled8.png)

First, reload the page and search for the Data.js network request and open the response tab.
Then copy the entire response, note in firefox-based browsers, you can filter by request type as was done in the images to js.

![Data.js contents console](https://github.com/Captain-ALM/KerboodleBookRipper/raw/wiki/Untitled9.png)

Then switch to the console tab and paste the response into the entry area and press enter.

![Console ajaxData](https://github.com/Captain-ALM/KerboodleBookRipper/raw/wiki/Untitled10.png)

The type in `ajaxData` and use the autocomplete on the index for the index key beginning with `cat` .

![Data.js console output](https://github.com/Captain-ALM/KerboodleBookRipper/raw/wiki/Untitled11.png)

Then press enter, right-click the result and press copy object.

![XML Notepad](https://github.com/Captain-ALM/KerboodleBookRipper/raw/wiki/Untitled12.png)
![XML Notepad Save](https://github.com/Captain-ALM/KerboodleBookRipper/raw/wiki/Untitled13.png)

Then paste this XML into notepad and then save the file.

# Converting the XML into a URL store

![RipXMLProgram](https://github.com/Captain-ALM/KerboodleBookRipper/raw/wiki/Untitled14.png)

Instead of running the normal program run the XML ripper.

![XML Path](https://github.com/Captain-ALM/KerboodleBookRipper/raw/wiki/Untitled15.png)

Enter the path of the XML file into the program.

![URL Store Path](https://github.com/Captain-ALM/KerboodleBookRipper/raw/wiki/Untitled16.png)

Enter the path to the URL store.

![XML Rip Finished](https://github.com/Captain-ALM/KerboodleBookRipper/raw/wiki/Untitled17.png)

This shows the completion of the XML ripping operation.

# Use the URL store in the URLDownloader

![Store Path Entry](https://github.com/Captain-ALM/KerboodleBookRipper/raw/wiki/Untitled18.png)

Enter the path to the URL store.

![Folder Entry](https://github.com/Captain-ALM/KerboodleBookRipper/raw/wiki/Untitled19.png)

Enter the path for the folder where the images are saved.

![pdf path entry](https://github.com/Captain-ALM/KerboodleBookRipper/raw/wiki/Untitled20.png)

Enter the path to save the PDF.

![pdf saved](https://github.com/Captain-ALM/KerboodleBookRipper/raw/wiki/Untitled21.png)

This shows the completion of the PDF save operation.