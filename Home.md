Welcome to the LyncPresence wiki!
This project is created using MicroSoft's Lync API to monitor presence of employee which is further enhanced to notify via SMS & Email.

After running code, the GUI looks like below:


![screenshot 2016-06-07 10 16 18](https://cloud.githubusercontent.com/assets/5523584/15863556/130d8494-2c99-11e6-836b-42de3d095285.png)

It is necessary to run the project & also the Lync application, to get notification when specific user status is changed.
In the code, it monitors two specific user, when both of their status is Away, this application can send email and also send sms using google voice via curl. For sms sending, it also shows how to setup WebProxy and then how to send curl WebRequest with Headers, Cookies, post data, etc.

This project is enhanced from Lync SDK sample code (PresencePublication) and the main code that needs to be modified is MainWindow.xaml.cs
