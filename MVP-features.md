# The GrowthTracker Table:
is designed to log and track users' personal growth metrics, helping them measure progress over time. Here’s a breakdown of each field and its purpose:
## tracker_id: 
This is the primary key for each growth tracking entry. It uniquely identifies each record, allowing the database to differentiate one entry from another.
## user_id: 
This is a foreign key (FK) that links each growth record to a specific user in the User Table. This association ensures that each growth entry is tied to the user who logged it.
## metric: 
This field represents the type of growth metric being tracked, such as "mindfulness," "fitness level," or "productivity." It helps categorize different types of personal growth areas.
## progress: 
This field holds the user’s current progress for the specified metric. This could be a percentage, a score, or any other measure that reflects the user’s advancement in that area.
## target: 
This field represents the user’s goal or target value for the metric, providing a benchmark they’re aiming to reach. It helps users see how far they are from achieving their growth goal.
## date_logged: 
This field stores the date on which the growth data was recorded. By tracking the date, users can see how their progress changes over time.

# Journal Table is designed to store individual entries that users write. Here’s a breakdown of each field and its purpose:
## journal_id: 
This is a unique identifier for each journal entry, usually set as a primary key. It helps distinguish one journal entry from another.
## user_id: 
This is a foreign key (FK) that references the user_id in the User Table. It links each journal entry to a specific user, ensuring that each entry is associated with the user who created it.
## title: 
This field holds the title of the journal entry, allowing users to label or summarize their entries.
## content: 
This is where the main text of the journal entry is stored. It contains the full text that the user has written for their journal entry.
## created_at: 
This field captures the date and time when the journal entry was created. It’s useful for tracking when each entry was made.
## updated_at: 
This field records the date and time of the most recent update to the journal entry. It’s helpful for keeping track of edits over time.

# partial feature: prompts:
## Storage of Prompts: 
The Prompts Table stores all the available journaling prompts in the application’s database. By keeping prompts in a database table, the system can easily add, update, or delete prompts without hard-coding them in the application’s frontend or backend logic. It also allows for scalability and flexibility if you want to add new prompts over time.
## Retrieving Prompts: 
The prompts can be retrieved by the application based on certain conditions or user interactions. For example:
## Random Prompt Generation: 
When a user wants to start journaling but doesn’t have a specific topic in mind, the app can pull a random prompt from the Prompts Table to display.
## Thematic Prompt Selection: 
If the prompts are categorized by theme (e.g., gratitude, reflection, goals), users could choose a theme, and the app retrieves relevant prompts from the table.
## Daily Prompt Feature: 
The app could present a "Prompt of the Day" to encourage daily journaling, selecting one prompt each day to display to all users.