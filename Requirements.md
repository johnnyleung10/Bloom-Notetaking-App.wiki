## Baseline Definition

* Application should be easy to launch. There should also be a way to exit.
* Application, should be full-screen. Resizing is optional.
* Determine and use standard gestures for the functionality that is supported.
* Functionality should be discoverable i.e. users should be able to easily figure out what they can and cannot do!
* Data should never be lost!
* Rotating the device, or exiting the application should never lose data. The convention on mobile is to automatically save and restore data without prompting the user.
* Store data in the cloud.

## Functional Requirements

### Basic Note App Functions
* Create, delete, edit, save notes.
* List view, search, sort, categorization.

### Daily Entry
* Template: thoughts, action steps, daily prompt.
* New daily entry created every day.
* Calendar view of all daily entries.
* Store a mood (sad, angry, happy, etc)

## Non-Functional Requirements

* The application should launch and restore all state in less than 5 seconds on our target platform. We will measure this by manually timing execution during integration testing.

Through profiling, we were able to track the times for basic operations in the app and checked that the time was under the limit (took around 0.3 seconds).

* Intuitive interface, easy to jot down thoughts
Surveyed users(friends), and showed them our design. 

Checked that they were able to easily learn what each functionality in the app did.