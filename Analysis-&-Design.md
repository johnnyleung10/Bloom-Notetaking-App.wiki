# High-Level Architecture

![CS_398_System_Diagram](uploads/fe58cfeab74a05b5f81ab53c498509a8/CS_398_System_Diagram.png)

The diagram above is the same one that was presented in our Design Review. No changes were made to the diagram; we used a layered architecture on the Android side which communicated with a Spring Backend.

# Design Patterns

## Observer Pattern

We implemented the Observer Pattern throughout our app to update the UI when the models change. Observers were created so that a function that updates the UI was called whenever the view model was updated.

This pattern was very useful because it allowed us to simply update the view model without needing to manually update the UI every time. Since the fragment subscribed to the view model, it was updated automatically whenever the view model changed.

## Singleton Pattern

We also used the Singleton Pattern for the `FileManager` and the `DailyEntryManager`. Each fragment could then access the same instance of these classes. 

The Singleton design pattern was useful because it ensured consistency between fragments since the lists of notes, folders and daily entries were stored in the managers.