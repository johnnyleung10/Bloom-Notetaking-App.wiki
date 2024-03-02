# Testing Strategy

Our strategy was to first write unit tests when creating a new class with business logic in it. We then wrote integration tests to test higher level functions that had multiple smaller side-effects. For example, updating a note may consist of renaming it, updating its contents and updating its last-modified date.

We were able to perform tests for creation, reading, updating and deleting **notes**, **folders** and **daily entries**. We also wrote tests for features such as renaming and moving notes and folders.

The main components that were tested were:
- The `FileManager`, which is responsible for all operations on notes and folders
- The `DailyEntryManager`, which is responsible for all operations on daily entries
- All models (Files, Notes, Folders, Daily Entries)

We used **JUnit 5** for testing. This framework supported our needs adequately as it allowed us to:

- Arrange the conditions for our test (e.g. creating a new note in a folder)
- Act (e.g. move the note to another folder)
- Assert (e.g. ensure the note is now located in the new folder)