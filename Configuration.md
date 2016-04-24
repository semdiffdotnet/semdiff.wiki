#What is being configured?

The configuration file sets the authentication user name and authentication key. It also has an optional field to handle line endings. 

#Why authenticate?

GitHub only allows for 60 unauthenticated API calls per hour. Authentication allows SemDiff to run better over the long term. While there is a cap  of 5000 authenticated API calls per hour, it would require an extremely large project to hit.

#Why line endings?
Different operating systems use different line endings. Windows uses CRLF(\r\n). Linux and OSX use LF(\n). How SemDiff looks at files, these different line endings will cause conflicts that should not exists. To handle this problem, SemDiff normalizes line endings. The configuration file allows a user to set this, but it uses a default value of CRLF.

#Setup

After installation, a .semdiff folder is created within the repository (it is automatically added to .gitignore). Within this folder is a file named "User_Config.json". The basic layout for the file is already written and just needs to be filled in.

Initially the file looks like this:

![](http://i.imgur.com/NFGAPz4.png?1)


Edit this file and add a username and authentication token, like this:

![](http://i.imgur.com/6YmIvPu.png)

Don't forget to add the quotation marks around your username and authentication token. Additionally, if preferred, line endings can be changed to LF.