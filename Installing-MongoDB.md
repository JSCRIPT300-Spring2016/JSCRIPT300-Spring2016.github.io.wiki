**Installing MongoDB on MacOS:**

These instructions are based on the [Youtube video](https://youtu.be/_WJ8m5QHvwc) created by MongoDB

**update:** [installation instructions](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/) from the MongoDB documentation

1. Find the download page: https://www.mongodb.org/downloads
2. Scroll down to where it says "Download and Run MongoDB Yourself"
3. Click the Download (TGZ) link to get the tarball onto your computer.
4. After it completes downloading, go to your terminal and switch to the Downloads directory: cd ~/Downloads
5. Un-tar the file by typing: tar xvf mongodb-osx-x86_64-3.2.6.tgz and hitting enter
6. That will expand the tarball and you'll see a bunch of files expand in-place.
7. Change to the bin directory: cd bin
8. If you do an ls in this directory, you should see the mongo files, specifically you want to see mongo and mongod
9. Become root by typing sudo bash
10. Make a new directory: mkdir -p /data/db
11. Type chmod 777 /data
12. Type chmod 777 /data/db
13. Type exit
14. Type ./mongod to get mongodb running
15. You should see mongodb starting up with it finally stating it's waiting for connections on port 27017
16. Open a new terminal window (cmd + t).
17. Check your present working directory by typing pwd and you should still be in the /bin directory.
18. Type ./mongo and you should enter the Mongo shell and see "connecting to: test" with a > and your cursor.
19. Switch back over to the terminal window where Mongo is running and kill it by hitting ctrl + c
20. Become root again by typing sudo bash
21. From the same bin directory that you should still be in, type cp * /usr/local/bin 
22. If you don't yet have a /usr/local/bin, then create those directorys while you're still root.
23. Type exit
24. Type which mongod and you should get /usr/local/bin/mongod
25. Change to your home directory by typing cd ~
26. Type mongod and you should see mongo start up again.

**Installing MongoDB on Windows:**

These instructions are based on the [Youtube video](https://youtu.be/sBdaRlgb4N8) created by MongoDB  

**update:** [installation instructions](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/) from the MongoDB documentation

1. Find the download page: https://www.mongodb.org/downloads
2. Scroll down to where it says "Download and Run MongoDB Yourself"
3. Click the Download (MSI) link to get the MSI installer onto your computer.
4. Click on the downloaded file to launch the installer and click next when prompted.
5. Accept the licensing agreement and click next. 
6. Pick the Complete install and click Install - click yes when it wants you to confirm.
7. Click Finish when prompted. 
8. The installer installed MongoDB in C:\Program Files\MongoDB\Server\3.2.6\bin
9. You should see a bunch of executables in this directory, mongo and mongod being the two you're most interested in.
10. Click on the start button, got to System, and click on Advanced System Settings
11. On the Advanced tab, click on Environment Variables
12. In the System variables section, scroll down until you see "Path" and click that line, then select Edit.
13. In the window that pops up, go to the end of the environment variables line, and make sure it has a semi-colon at the end.
14. From the explorer window where you've nagivated to your mongodb bin folder, copy the directory path then paste at the end of the environment variables line, immediately after where you added a semi-colon.
15. Click OK, then OK again.
16. Open up a new shell/command prompt and type md \data, then md \data\db
17. Type mongod and hit return - you should see mongodb start up with it finally stating it's waiting for connections on port 27017
18. Open another shell/command prompt and type mongo - you should see MongoDB shell version 3.2.6 connecting to: test with a > and cursor.