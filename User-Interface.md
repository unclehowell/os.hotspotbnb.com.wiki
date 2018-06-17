The user interfaces include: 

 - the mode select menu - which users see on boot up (after it self-installs)
 - the WaveOS Dashboard - which users see each time they go to access an app or change settings etc
 - the interactive demo - the interactive demo is a mirror of the Dashboard, which can be found in the website repo

CSS

The first thing I want to disclose is how we make the UI look perfect on each device.
See below a link to our stylesheet generator (Google Sheets):
https://docs.google.com/spreadsheets/d/1FE8A2UDSuPxLHwxye8yyAVhj-x80Noaz_lqS66Ohou4/edit?usp=sharing

This spreadsheet is a simply a table of all the devices users on our network use, with their physical screen resolution.
The spreadsheet will then autonomously do the following:
 - determine the pixel ratio of the device (although this can be overridden with a manual entry if it helps iron out bugs)
 - determines the logical pixel ratio
 - adjusts the class elements accordingly (for perfect fit to screen of all supported devices)
 - generated a few breakpoints to fill in the gaps between device sizes (should help with the interactive demo) 
 - generate two css URLS using a mail-merge type approach: producing a landscape and portrait css (separated for a bug fix). Here are the two outputs: 

 - https://docs.google.com/spreadsheets/d/e/2PACX-1vQQRpSkpCHUtlDlgB6JPpClF-SYXaXE4gk64_4J3iY8bfP3JXkKw4bE3yv_ctha-q0uBOj_Deij-R_Q/pubhtml?gid=2133397183&output=html&gridlines=false&chrome=false

 - https://docs.google.com/spreadsheets/d/e/2PACX-1vQQRpSkpCHUtlDlgB6JPpClF-SYXaXE4gk64_4J3iY8bfP3JXkKw4bE3yv_ctha-q0uBOj_Deij-R_Q/pubhtml?gid=1177999315&output=html&gridlines=false&chrome=false

 - the output css style-sheets are also date stamped to ensure the latest
 - devices on the network (and website interactive demo) can now grab the latest style-sheets during updates
 
 - this spreadsheet also generates the css (specific to each device) as a base64 image, which is set as a UI background
 - during testing we can then see if the UI can see what devices it's on.
 - this is not fully autonomous yet, but could be with some more work on the Google Scripts back end. 

 - this sheet is only to try to figure out a one-formula-for-all script.
 - as the sheet is updated and maintained it will eventually become much more autonomous, intelligent and accurate. 
 - I believe it's possible to capture device data through analytics, feed it autonomously into this system and witness the design update itself to support the new device instantaneously. 

maintaining style-sheets can be tedious  and so can supporting all the devices out there. 
This spreadsheet is designed to simplim 