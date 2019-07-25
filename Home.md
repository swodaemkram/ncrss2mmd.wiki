**Welcome to the ncrss2mmd wiki!**


This project has sprung from my need to be able to be alerted to a file download happening on my NextCloud Server.
I always monitor my MatterMost server on my phone and thought why isn't there some easy wasy to alert me on MatterMost when someone downloads something. After doing a little research I found that NextCloud publishes all the activity on the server to a RSS feed we know RSS is XML. Then I did some research on MatterMost and found that it was really easy to create a WEB-Hook but of course it wanted its data in JSON format. So what I needed to do was have something that would pull the RSS feed parse it to get the data I wanted then send that dat in JSON format to a Inbound WEB-Hook on my MatterMost server. Turns out it was way more easy then I expected.

So since C and C++ are the languages I feel most comfortable with I decided to write a daemon in C++ that would live on my NextCloud server it doesn't have to but that seemed to make the most since to me. So I wrote **ncrss2mmd** **(NextCloud RSS to MaterMost Daemon)** a daemon that would go check the RSS Feed from my NextCloud server every 5 seconds. Parse the XML RSS Feed to get the latest activity if nothing has changed since the last time it checks it goes back to sleep for 5 seconds and checks again. If something new has been added it will convert the message to JSON format and send it to my MatterMost server and I get an alert and detailed information of what is going on. 

So this wiki will be my attempt to document what it takes to install this and get it working.

As of **07-22-2019** it is in **very much beta state**. It seems to function but I am still in the middle of testing it. 

So the easiest way to install this is and I am assuming that you also will be installing it on your NextCloud server and your NextCloud Server is running some Linux Variant. Would be to copy the binary from the **ncrss2mmd/Debug/ncrss2mmd** this binary is a 64bit AMD build and should run on any system that has an Intel or AMD cpu and running some variant of Linux. You will also need to get the **ncrss2mmd.conf** configuration file and put it in your **/etc** directory. Then edit it to match your requirements. I will explain that in detail next.

The configuration file is a simple text file and the way it is formatted is like so.

The First line is the URL of the NextCloud RSS Feed This is located here.

The Second line is the URL of your MatterMost Web-Hook once again I will post a screen shot of were to find that.

then a word or two to populate a filter for example for me the word is download. I don't care about other events I just want to be alerted on a download. If this is none or all you will get notification of all activity published in the RSS feed.

The last line, line number 4 is a sent from line to add to the message like from NextCloud Monitoring System this will be added to the message sent to MatterMost.

***

**this is a copy of a normal ncrss2mmd.conf file.**

`https://test.kyin.com/index.php/apps/activity/rss.php?token=vnGikF4ieN0sZpz7p4u76mK`
`http://test.kyin.com:8065/hooks/6c78zsda45yasdmoasdasdasdtzae`<br>
`download`<br>
`sent from your NextCloud server...`<br>
`10`


***
for testing set the third line to none. 

After these two files are in place and the ncrss2mmd.conf has been setup all we need to do to test is run 'sudo ./ncrss2mmd'
this should start the daemon so we can test. now point you browser at your NextCloud instance and do any action share a file or unshare a file or what ever. You should get an alert on your mattermost channel that the Web-Hook was setup for. If not look at the /var/log/ncrss2mmd.log and see what went wrong.

After your testing is working you may run ncrss2mmd as a daemon by using the command `sudo ./ncrss2mmd &`


***
After the daemon has been tested I will add some features like checking for only a single running instance and adding a log rotate feature and if enough people give a hoot about this I will setup a .deb package for it.


***
 I have added a new line to the ncrss2mmd daemon and now a change in the delay between checks is easy to do.
***
also changing the address to any RSS FEED will allow updates to be sent to the MatterMost server  
 
 
  


