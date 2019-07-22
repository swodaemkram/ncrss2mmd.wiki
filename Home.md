Welcome to the ncrss2mmd wiki!

This project has sprung from my need to be able to be alerted to a file download happening on my NextCloud Server.
I always have monitoring my MatterMost server on my phone and thought why isn't there some easy wasy to alert me on MatterMost when someone downloads something. After doing a little research I found that NextCloud publishes all the activity on the server to a RSS feed we know RSS is XML. Then I did some research on MatterMost and found that it was really easy to create a WEB-Hook but of course it wanted its data in JSON format. So what I needed to do was have something that would pull the RSS feed parse it to get the data I wanted then send that dat in JSON format to a Inbound WEB-Hook on my MatterMost server. 
