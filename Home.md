**Welcome to the ncrss2mmd wiki!**


This project has sprung from my need to be able to be alerted to a file download happening on my NextCloud Server.
I always monitor my MatterMost server on my phone and thought why isn't there some easy wasy to alert me on MatterMost when someone downloads something. After doing a little research I found that NextCloud publishes all the activity on the server to a RSS feed we know RSS is XML. Then I did some research on MatterMost and found that it was really easy to create a WEB-Hook but of course it wanted its data in JSON format. So what I needed to do was have something that would pull the RSS feed parse it to get the data I wanted then send that dat in JSON format to a Inbound WEB-Hook on my MatterMost server. Turns out it was way more easy then I expected.

So since C and C++ are the languages I feel most comfortable with I decided to write a daemon in C++ that would live on my NextCloud server it doesn't have to but that seemed to make the most since to me. So I wrote **ncrss2mmd** **(NextCloud RSS to MaterMost Daemon)** a daemon that would go check the RSS Feed from my NextCloud server every 5 seconds. Parse the XML RSS Feed to get the latest activity if nothing has changed since the last time it checks it goes back to sleep for 5 seconds and checks again. If something new has been added it will convert the message to JSON format and send it to my MatterMost server and I get an alert and detailed information of what is going on. 

So this wiki will be my attempt to document what it takes to install this and get it working.

As of **07-22-2019** it is in **very much beta state**. It seems to function but I am still in the middle of testing it. 



