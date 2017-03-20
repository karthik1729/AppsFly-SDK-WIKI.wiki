### Configuration

	PROJECT_ID : "58c68e8b862dc10011305adb"
	MICROAPP_ID : "58c68e97862dc10011305adc"
	This is staging association key. You will be assigned your prod association by MeraEvents Dev Team and provided.
	ASSOCICATION_KEY : "0bc7bd4d-56fb-4801-9216-f1fb5d311ac1"

### Intents
	Intent Name: get_event_list
	USER_CONTEXT_IN_JSON_FORMAT(or Intent Data): {}

	Intent Name: get_ticket_details
	USER_CONTEXT_IN_JSON_FORMAT(or Intent Data): {eventId:EVENT_ID}

	Intent Name: get_event_details
	USER_CONTEXT_IN_JSON_FORMAT(or Intent Data): {eventId:EVENT_ID}

	Intent Name: show_ticket
	USER_CONTEXT_IN_JSON_FORMAT(or Intent Data): {emailId:EMAIL_ID,signupId:SIGNUP_ID}

### Sample Data
	EVENT_ID:110571
	EMAIL_ID:akshay.tiwari@appsfly.io
	SIGNUP_ID:877846