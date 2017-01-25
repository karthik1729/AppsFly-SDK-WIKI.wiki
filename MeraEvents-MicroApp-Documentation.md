###Configuration

	PROJECT_ID : "580d9f43cea2f3000ffe492e"
	MICROAPP_ID : "58121c92cea2f3000ffe4930"
	This is staging assiciation key. You will be assigned your prod association by MeraEvents Dev Team and provided.
	ASSOCICATION_KEY : "7d1180fa-c902-4797-9856-8bf6bb263849"

###Intents
	Intent Name: get_event_list
	USER_CONTEXT_IN_JSON_FORMAT(or Intent Data): {}

	Intent Name: get_ticket_details
	USER_CONTEXT_IN_JSON_FORMAT(or Intent Data): {eventId:EVENT_ID}

	Intent Name: get_event_details
	USER_CONTEXT_IN_JSON_FORMAT(or Intent Data): {eventId:EVENT_ID}

	Intent Name: show_ticket
	USER_CONTEXT_IN_JSON_FORMAT(or Intent Data): {emailId:EMAIL_ID,signupId:SIGNUP_ID}

###Sample Data
	EVENT_ID:110571
	EMAIL_ID:akshay.tiwari@appsfly.io
	SIGNUP_ID:877846