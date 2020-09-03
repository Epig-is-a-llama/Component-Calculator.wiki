## Creating Databases
The program is designed to allow for easy creation of databases and then possible publication which will lead to the database being added to the list of databases users can pick from to have installed when they first update or install the program.
### Creating the base file
As the form the program needs databases in is not by any extent the most easy to build or read the dev-tools module includes a tool to convert the databases from a simple to make format, to the format used by the program. To create your own database you will need to produce a .txt file with the contents of what you want to go in the database in the form (Please note that words surrounded by `*example*` are variables the user must correctly configure):

`Entry-*Product one*`

`*Units produced*`

`*Ingredient one*`

`*Units of ingredient one*`

`End of entry`

It is also worth noting several things about the system. If you have an entry named `End` the users of the database will not be able to use that as entering end will lead to the program assuming the end of the inputs the user wants to give has been reached. Even if just one unit is produced the number `1` is still needed and all numbers put in as units must be Arabic numbers (so 1,2,3 etc as opposed to one,two,three or i,ii,iii).
### Converting the database
To have your database converted to the form that can be used by the program you must copy your base file to `C:\Component-Calculator\dev-tools\un-compiled_databases`. Once the file has been moved there you can then start the `Database Build.cmd` file found in the dev-tools folder. Once you open it the program will ask you the name of the base file in the un-compiled databases folder (don't include the file extension). Once you put that in it will ask you what you wish you have the finished database to be called (the name may be the same if the file already has the final name as its name). Once that is done the program will then ask you to setup the options for the database and then with that done it will make a .zip and .exe version of the database for you.
### Installing your database
This involves using the .exe file for an automatic installation to your computer. Or alternatively you may use the .zip version and extract it into the `C:\Component-Calculator\databases` folder for a manual installation.
### Testing your database
To test your database it is vital you ensure it has been installed to the `C:\Component-Calculator\databases` in that folder you should find a folder named with the name of the database. Inside that folder there should be one file for each entry as well as a settings file. If these are all present the database has been successfully installed. The next step is to test the database by launching the program with the `launch.cmd` and then selecting your database and using it to ensure it is calculating correctly. If all is working as intended you now have your own database.
### Getting your database published
Having your database published is very simple simply go to the repository on GitHub and log in (or create an account) and then fork the repository and in that fork go to the `Component-Calculator\installers` once there select the latest major version folder in there go to the database folder. From there then put the base `.txt` file in the `uncompiled` folder in addition ensure its renamed to the final name. Then put the `.zip` file in the `zip-files` folder and repeat with the `.exe` installer to the `exe-installers` folder. Once all of this has been completed then open a pull request to merge your changes to the master branch of the base. And if you have done everything right it should be accepted and your database will feature in all releases of the same major version it is also worth noting that all database `.exe` installers are tested on a dummy computer before the public release this is done in the interest of security. Please note that after a major update your database will need to be updated to be included in future versions. But after normal updates there is no need to update the database however these updates will tend to allow for more options for the databases meaning improved functionality so it is greatly encouraged that you update after these updates. After patches no changes which will affect databases will have been made meaning there is no need to update the databases and infact in many cases patch releases are for adding newly published databases.