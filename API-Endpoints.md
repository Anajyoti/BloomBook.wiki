# Authentication
POST /signup - Create new user account
POST /login - User login
GET /logout - User logout


# Growth-Tracker:

GET /growth-tracker - Fetch all growth tracker entries for the currently authenticated user. eg. tracker_id, metric, progress, target, date_logged. 

POST /growth-tracker - Allow users to add a new growth metric to track their progress.

GET /growth-tracker/<tracker_id> - Display detailed information about a selected growth tracker entry.

PUT /growth-tracker/<tracker_id> - Update an existing growth tracker entry.

DELETE /growth-tracker/<tracker_id> - Delete a specific growth tracker entry by its tracker_id.


# Journal: 

GET /journals - Fetch all journal entries for the currently authenticated user.
 
POST /journals- Allow users to add new journals to track their reflections.

GET /journals/<id> - Retrieve a specific journal entry by its journal_id.

PUT /journals/<id> - Update an existing journal entry.

DELETE /journals/<id> - Delete a specific journal entry by its journal_id.