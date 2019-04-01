## UML Classes

### Base Classes Diagrams (Updated 03-31-2019):
![](https://github.com/cmput301w19t06/TheUndesirableJackals/blob/master/docs/UMLDiagrams/UML-0.0.4.png)

### UI Diagrams:
![](https://github.com/cmput301w19t06/TheUndesirableJackals/blob/master/docs/UMLDiagrams/UI%20UML%202.0.jpg)

### Firebase Layout (Updated 01-04-2019):
```
{
	"books" : {
		ISBN : {
			"author" : String,	
			"categories" : String,
			"isbn" : String,
			"thumbnail" : String,
			"title" : String
		}
	}
	"descriptions" : {
		Book Unique Key: {
			"bookInformationKey" : String,
			"bookPhoto" : String,
			"description" : String,
			"isbn" : String, 
			"owner" : String, 
			"status" : String
		}
	}
	"deviceToken" : {
		userName : String
	}
	"friends" : {
		userName : {
			"userList" : {
				"email" : String,
				"phoneNumber" : String, 
				"userName" : String,
				"userPhoto" : String
			}
		}
	}
	"messages" : {
		userName : {
			senderKey : {
				"from" : String,
				"message" : String,
				"receiverKey" : String,
				"seen" : Boolean,
				"senderKey" : String 
				"to" : String
			}
		}
	}
	"registered" : {
		"uid" : {
			uid : userName
		}
		"username" : {
			userName : {
				"email" : String,
				"phoneNumber" : String,
				"userName" : String,
				"userPhoto" : String
			}
		}
	}
	"requests" : {
		userName : {
			Book Unique Key : {
				"bookRequestBorrowKey" : String,
				"bookRequestLendKey" : String,
				"bookRequested" : {
					"bookInformationKey" : String,
					"bookPhoto" : String,
					"description" : String,
					"isbn" : String, 
					"owner" : String, 
					"status" : String
				}
				"borrower" : {
					"email" : String,
					"phoneNumber" : String,
					"userName" : String,
					"userPhoto" : String
				}
				"currentStatus" : String,
				"pickUpLocation" : {
					"latitude" : Double,
					"longitude" : Double
				}
			}
		}
	}
	"users" : {
		uid : {
			"favoriteBooks" : {
				ISBN : Book Unique Key
			}
			"ownedBooks" : {
				ISBN : Book Unique Key
			}
			"pickUpLocation" : {
				"latitude" : Double,
				"longitude" : Double
			}
			"userInfo" : {
				"email" : String,
				"phoneNumber" : String,
				"userName" : String, 
				"userPhoto" : String
			}
		}
	}
}
```			