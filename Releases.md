# Table of Contents
* [Sprint 1 Info](#sprint-1)
* [Sprint 2 Info](#sprint-3)
* [Sprint 3 Info](#sprint-3)

# Sprint 1
### Goal
The goal of sprint 1 is to setup the app infrastructure and get some of the basic note taking feature released.
### Release Notes/Major Features
* Plain text note editing
* Folders to store notes
* Ability to move notes between folders
* Create and delete folders and notes
* Automatic local saving of notes and folders
### APK
[Version 1.1](/johnnyleung10/Bloom-Notetaking-App/blob/master/Wiki/Sprint_1_APK.zip)

# Sprint 2
### Goal
The goal of sprint 2 is to get all of the required note features complete and setup a cloud backend that synchronizes with the local app. Also, we dedicated some time to patching bugs created during sprint 1.
### Release Notes/Major Features
* Fixed bug where user could not rename a folder
* Fixed bug with user trying to move notes between folders
* Fixed bug where the title of the note would not update
* Fixed bug where the title of the note would be multiple lines 
* Fixed bug where clicking on the folder in edit mode would navigate inside the folder
* Added recently deleted notes
* Added backend Spring Boot service
* Added logic to synchronize the locally stored notes with notes stored in the cloud
* Added searching/sorting for notes and folders
* Enabled folder names to be changed without going through the edit menu 
### APK
[Version 1.2](/johnnyleung10/Bloom-Notetaking-App/blob/master/Wiki/Sprint_2_APK.zip)

# Sprint 3
### Goal
The goal of sprint 3 is to add the Daily Entry to the app. As this is the final sprint we added a profiler to help collect data about how the app is performing. Also, we dedicated some time to patching bugs created during sprint 2.
### Release Notes/Major Features
* Fixed a bug with deleting notes while not connected to the cloud service
* Fixed a bug where deleted folders would cause sorting folders to behaviour incorrectly
* Added profiler to time different features in the app
* Added a Daily Entry page where the user can answer a daily prompt, submit an image, and select a mood for that day 
* Added a calendar view where the user can view previous Daily Entry responses
* Added error handling to the backend service
* Changed the UI after the user navigates to a folder with no notes in it
### APK
[Version 1.3](/johnnyleung10/Bloom-Notetaking-App/blob/master/Wiki/Sprint_3_APK.zip)