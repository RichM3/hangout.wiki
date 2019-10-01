```
HTML

	•	GET / StaticPagesController#root


API Endpoints

users

	•	GET /api/users - returns the user information and user groups subscribed to and events
	•	POST /api/users - sign up
---------------------------
	•	GET /api/users/:id - show
	•	PATCH /api/users/:id - edit
	•	get /api/groups/:group_id/users - index - (list users groups)
	•	get /api/events/:event_id/users - index - (list user's events)

session

	•	POST /api/session - log in
	•	DELETE /api/session - log out

groups

	•	GET /api/groups - list of all groups a user may join
	•	GET /api/groups/:id - return one group info
	•	POST /api/groups/:id - creates a group
	•	PATCH /api/groups/:id - edit a group (leader)
	•	DELETE /api/groups/:id - removes a group from your account

events

	•	POST /api/groups/events - RSVP to an event
	•	DELETE /api/groups/events - Cancel an RSVP

```