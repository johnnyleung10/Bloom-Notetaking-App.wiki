## CS 398 Project: Android application development
# Winter 2022 Final Report
**Bloom**: A note-taking app for Pixel 3 XL.  

![icon](/johnnyleung10/Bloom-Notetaking-App/blob/master/Wiki/icon.png)

Team 104: Ajay Sharma, Johnny Leung, Lucas Harvey, and Yolanda Yu.   

We meet MWF through the week. Meeting minutes are tracked [here](https://github.com/johnnyleung10/Bloom-Notetaking-App/tree/master/Meeting%20Minutes) and Daily Standups are tracked [here](https://github.com/johnnyleung10/Bloom-Notetaking-App/tree/master/Daily%20Standup)


## Project Details
1. [Introduction](/johnnyleung10/Bloom-Notetaking-App/wiki/Introduction)
1. [Requirements](/johnnyleung10/Bloom-Notetaking-App/wiki/Requirements)
1. [Project Plan](/johnnyleung10/Bloom-Notetaking-App/wiki/Project-Plan)
1. [User Persona](//johnnyleung10/Bloom-Notetaking-App/wiki/User-Persona)
1. [Analysis & Design](/johnnyleung10/Bloom-Notetaking-App/wiki/Analysis-&-Design)
1. [Implementation](/johnnyleung10/Bloom-Notetaking-App/wiki/Implementation)
1. [Testing](/johnnyleung10/Bloom-Notetaking-App/wiki/Testing)
1. [Releases](/johnnyleung10/Bloom-Notetaking-App/wiki/Releases)
1. [Profiler](/johnnyleung10/Bloom-Notetaking-App/wiki/Profiler)


## Usage Instructions
Here are some basic instructions for using Bloom.  

Refer to screenshots [here](/johnnyleung10/Bloom-Notetaking-App/tree/master/Wiki/Screenshots), specific ones are linked to each section as well

[Folders Tab](/johnnyleung10/Bloom-Notetaking-App/tree/master/Wiki/Screenshots/folders.png)
* Notes-New to create a new note (automatically goes in the uncategorized folder)
* Notes-More Actions-New to create a new folder
* Notes-More Actions-Select-Delete to delete the selected folder(s)
* Notes-More Actions-Select All to select all none default folders
* Notes-More Actions-Deselect All to deselect all folders
  

[Notes Tab (More Actions Toggled)](/johnnyleung10/Bloom-Notetaking-App/tree/master/Wiki/Screenshots/more-actions.png)
* Notes-Folder-New to create a new note in the current folder
* Notes-Folder-More Actions-Select All to select all notes in the current folder
* Notes-Folder-More Actions-Deselect All to deselect all notes in the current folder
* Notes-Folder-More Actions-Select-Delete to delete the selected note(s) (deleted notes would be moved to Recently Deleted, if it's already in Recently Deleted, it will be permanently deleted)
* Notes-Folder-More Actions-Select-Move to move the selected note(s) to another folder
  

[Search Notes](/johnnyleung10/Bloom-Notetaking-App/tree/master/Wiki/Screenshots/search.png)
* Notes-Search Field to search for desired note(s)
* Notes-Sort-Select Sort By to sort current notes/folders
* Notes-Order By to change the ascending/descending display of the sorted notes/folders
  

[Note Editing Page](/johnnyleung10/Bloom-Notetaking-App/tree/master/Wiki/Screenshots/notes.png)
* Notes-Folder-Note-Bold to make text **bold**
* Notes-Folder-Note-Italics to make text *italics*
* Notes-Folder-Note-Underline to make text <ins>underlined</ins>
  

[Prompt Page](/johnnyleung10/Bloom-Notetaking-App/tree/master/Wiki/Screenshots/prompt.png)
* Prompt-Answer to answer the daily prompt
* Prompt-Add Details to create a daily journal note
* Prompt-Add Image to add an image supporting the prompt answer
* Prompt-Mood to choose a mood for the day
* Prompt-Submit to submit the entire entry (cannot be modified after submitted)
  

[Calendar Page](/johnnyleung10/Bloom-Notetaking-App/tree/master/Wiki/Screenshots/calendar.png)
* Prompt-Calendar to view a collection by month of previous daily entry submissions 
* Prompt-Calendar-Prompt to go back to today's prompt
* Prompt-Calendar-Select to view the selected date's daily entry 
* Prompt-Calendar-Select-Delete to delete the selected date's daily entry 
  

## Installation Instructions

To install the final version of **Bloom**, use the version 1.3 installer below.

[Version 1.3](/johnnyleung10/Bloom-Notetaking-App/tree/master/Wiki/Sprint_3_APK.zip) represents the final product release.

To view previous releases of the app visit the [Releases](/johnnyleung10/Bloom-Notetaking-App/wiki/Releases) page.

### Backend

First, clone this repository to your device. Open the folder `NoteAppService` in IntelliJ and run `NoteAppServiceApplication` by clicking the green arrow at the top right.