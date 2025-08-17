This is a web-application where you can keep track of your anime watchlist based on entries you can add by yourself. This DB application is for local use only.

To use this application, you need to add your DB credentials to the application.properties and start the SQL Server (I use MySQL for this, but since my code uses Hibernate, you might be able to use any compatible DB application here, if that causes no issues with the HTML files). Once the SQL Server is running, you can start the application in any Java IDE (I used IntelliJ); this application requires Java 21.

Once the application is running, it'll create missing tables (if they don't exist already) and will open a browser tab.
There, you can create new entries, filter for entries based on specific attributes, and edit existing entries.

New entries: When you add a new entry, you can set its title, genre(s), status (regarding your state with watching the show), and personal rating on whether you'd recommend it.

Editing: When you clicked on the edit button of an entry, you can change its Title, status, rating. In this view, you can also do 2 more things: You can delete the entry, and you can add an event.

Events: When you add an event, you can set a specific day in the future and give the event a description. When the event is added, you can save this change by pressing the save-button. This will bring you back to the main view. The event description is visible in the db table of the main view. When the current day is equal to or later than the day in the event, it'll set the entry's status to "watching" and it'll show up at the top of the table. This feature is mainly intended for when a new content has a release you want to mark, for set time frames where you want to be reminded of the anime to check on whether any new content exists, or if you plan to watch an anime (again) on a specific day.