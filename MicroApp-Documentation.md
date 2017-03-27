### Configuration

	PROJECT_ID :       "58c68e8b862dc10011305adb"
	MICROAPP_ID :      "58c68e97862dc10011305adc"
	ASSOCICATION_KEY : "0bc7bd4d-56fb-4801-9216-f1fb5d311ac1"
        
This is staging association key. A production association key will be provided by the Service Provider's Dev Team.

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
	EVENT_ID:  110571
	EMAIL_ID:  xyz@appsfly.io
	SIGNUP_ID: 877846