Requirements are organized in sub-groups "must do", "should do" and "could do". The list in each sub-group is sorted in decreasing order of priority (1 having the highest priority). 

Stories are presented in the form:

       <ID number of story>
       As a <who/role>, I want <what/goal>. rationale: <why/benefit>
# wow Factor:

## User Stories:

1.     wow Factor 1
       As an owner or borrower, I want to be able to send text messages to other users.
       rationale: Option to communicate through the app for enquires regarding books.

1.     wow Factor 2
       As an owner or borrower, I want to be notified of new messages. Rationale:
       Display new messages to users so they can respond as quickly as they can.

1.     wow Factor 3
       As an owner or borrower, I want to view a list of all my conversations sorted 
       from most recent to oldest. Rationale: Able to see all message history and 
       continue conversations.
1.     wow Factor 4
       As an owner or borrower, I want to be able to add other users to my friendlist.
       Rationale: Have a list of people of interest.

1.     wow Factor 5
       As an owner or borrower, I want to accept friend requests. Rationale: Gives the
       option to be selective with the people added to the friend list. 

1.     wow Factor 6
       As an owner or borrower, I want to decline friend requests. Rationale: Gives the
       option to be selective with the people added to the friend list.

1.     wow Factor 7
       As an owner or borrower, I want to see friend recommendations on the basis of 
       common books borrowed/owned, friends in common and search history. Rationale: 
       Give the users the option to meet new people.

## Use Cases:

### Start Conversation:

*      Title: "Start New Conversation"
       Primary Actor:  Book Owner
       Goal in Context:  To send and receive real time messages
       Trigger:  A borrower is accepted to borrow a book, and no conversation exists already.  OR a friend list conversation is selected 
       Scope:  Individuals communicating within the app, a small activity which is the subset of the whole borrowing task 
       Level:  ! (User Goal)
       Stakeholders and Interests:  Owners and Borrowers, they would like communication without giving out personal details
       Precondition:  Book is available, and Owner has accepted a specific borrower to borrow the book
       Post condition:  Conversation is created between two users.

*      Basic Flow:  
       1- Owner selects an owned book that has requests
       2- Owner selects the desired borrower they want to lend the book out to
       3- Conversation between the users is created automatically

### Add a Friend:

*      Title:  Add a Friend
       Primary Actor:  Book Enthusiast
       Goal:  To add a suggested friend to "friends list"
       Trigger:  Book Enthusiast selects "Find Friends"
       Scope:  One of the main features of the app, a full activity creation
       Level:  ! (User Goal)
       Stakeholder and Interests:  The users of the app, interested in finding new friends or new book suggestions from people with common interests
       Precondition:  Users have common books/interests
       Post condition:  User is sent a Friend request

*      Basic Flow:
       1- User selects "Find Friends"
       2- App aggregates all owned and borrowed books from triggering user
       3- App finds other users with similar (some books in common) interests
       4- Suggested Friends are listed in order of most similar
       5- Friends get sent a friend request

### Send a Message:

*      Title: Send Message
       Participating Actors: Owner (primary), Borrower
       Goal: Send a message to another user
       Trigger: User selects the option to send a message
       Precondition: Conversation between users exists      
       Post condition: Message will be sent to the respective user

*      Basic Flow:
       1- User selects the option to send a message
       2- System prompts the user to enter the receiver's message
       3- User writes the receiver's message
       4- System sends the message



# Other Functionalities:
## **Must do:**
1.     US 02.01.01
       As an owner or borrower, I want a profile with a unique username and 
       contact information. Rationale: Unique accounts and basic contact info to display.

1.     US 01.01.01
       As an owner, I want to add a book in my books, each denoted with a clear, 
       suitable description (at least title, author, and ISBN). Rationale: Add books that
       will be displayed for other users to see and borrow.

1.     US 01.03.01
       As an owner or borrower, I want a book to have a status of one of: available, 
       requested, accepted, or borrowed. Rationale: Shows the current status of the book
       to other users.

1.     US 03.02.01
       As a borrower, I want search results to show each book not currently accepted or 
       borrowed with its description, owner username, and status. Rationale: Displays 
       books the user can currently borrow.

1.     US 03.01.01
       As a borrower, I want to specify a set of keywords, and search for all books 
       that are not currently accepted or borrowed whose description contains all the
       keywords. Rationale: Gives the user options to search for books they are 
       interested in.

1.     US 04.01.01
       As a borrower, I want to request a book that is not currently accepted 
       or borrowed. Rationale: Gives the user the option to borrow a book.

1.     US 04.03.01
       As an owner, I want to be notified of a request. Rationale: Display requests 
       so the user acts on other user's actions.

1.     US 04.04.01
       As an owner, I want to view all the requests on one of my books. Rationale: Users
       are able to see and accept requests.

1.     US 05.01.01
       As an owner, I want to accept a request on one of my books. (Any other requests 
       are declined.) Rationale: Users are able to lend books.

1.     US 05.02.01
       As an owner, I want to decline a request on one of my books. Rationale: User
       is able to choose who to lend their books to or discard requests when there 
       is more than one.

1.     US 05.03.01
       As a borrower, I want to be notified of an accepted request. Rationale: Display 
       requests so the user acts on other user's actions.

1.     US 01.05.01
       As an owner, I want to view a list of all my books, filtered by status. Rationale:
       Check current status of books.

## **Should do:**
1.     US 02.03.01
       As an owner or borrower, I want to retrieve and show the profile of a presented 
       username. Rationale: Check contact info.

1.     US 04.02.01
       As a borrower, I want to view a list of books I have requested, each book with 
       its description, and owner username. Rationale: Displays the books the user 
       have requested so they know what user they need to potentially contact if 
       the request is not answered.

1.     US 05.04.01
       As a borrower, I want to view a list of books I have requested that are accepted, 
       each book with its description, and owner username. Rationale: Show the books the 
       user is going to obtain and is currently waiting to get.

1.     US 06.03.01
       As a borrower, I want to view a list of books I am borrowing, each book with its
       description and owner username. Rationale: Shows the user the books they are 
       currently holding.

1.     US 01.04.01
       As an owner, I want to view a list of all my books, and their descriptions, 
       statuses, and current borrowers. Rationale: Check current status and info of 
       user's books.

1.     US 01.06.01
       As an owner, I want to view and edit a book description in my books. Rationale:
       Fixing mistakes or updating book info such as condition.

1.     US 01.07.01
       As an owner, I want to delete a book in my books. Rationale: Remove books users 
       no longer want to display or lend.

1.     US 02.02.01
       As an owner or borrower, I want to edit the contact information in my profile.
       US 09.01.01. Rationale: Update info.

1.     wow Factor 1
       As an owner or borrower, I want to be able to send text messages to other users.
       rationale: Option to communicate through the app for enquires regarding books.

1.     wow Factor 2
       As an owner or borrower, I want to be notified of new messages. Rationale:
       Display new messages to users so they can respond as quickly as they can.

1.     wow Factor 3
       As an owner or borrower, I want to view a list of all my conversations sorted 
       from most recent to oldest. Rationale: Able to see all message history and 
       continue conversations.

## **Could do:**
1.     US 08.01.01
       As an owner, I want to optionally attach a photograph to a book of mine.
       Rationale: show the condition of a book.

1.     US 08.02.01
       As an owner, I want to delete any attached photograph for a book of mine.
       Rationale: Do not show the condition of a book.

1.     US 08.03.01
       As an owner or borrower, I want to view any attached photograph for a book.
       Rationale: Se the condition of a book.

1.     wow Factor 4
       As an owner or borrower, I want to be able to add other users to my friendlist.
       Rationale: Have a list of people of interest.

1.     wow Factor 5
       As an owner or borrower, I want to accept friend requests. Rationale: Gives the
       option to be selective with the people added to the friend list. 

1.     wow Factor 6
       As an owner or borrower, I want to decline friend requests. Rationale: Gives the
       option to be selective with the people added to the friend list.

1.     wow Factor 7
       As an owner or borrower, I want to see friend recomendations on the basis of 
       common books borrowed/owned, friends in common and search history. Rationale: 
       Give the users the option to meet new people.

1.     US 09.01.01
       As an owner, I want to specify a geo location on a map of where to receive a 
       book when I accept a request on the book. Rationale: Show other users potential
       meeting places.

1.     US 09.02.01
       As a borrower, I want to view the geo location of where to receive a book I will
       be borrowing. Rationale: Gives the user an idea of where they need to pick up the 
       book.

1.     US 01.02.01
       As an owner, I want the book description by scanning it off the book
       (at least the ISBN). Rationale: Convenient for the user.

1.     US 06.01.01
       As an owner, I want to hand over a book by scanning the book ISBN code 
       and denoting the book as borrowed. Rationale: Convenient for the user.

1.     US 07.02.01
       As an owner, I want to receive a returned book by scanning the book ISBN 
       code to confirm I have it available. Rationale: Convenient for the user.

1.     US 07.01.01
       As a borrower, I want to hand over a book I borrowed by scanning the book ISBN 
       code to denote the book as available. Rationale: Convenient for the user.

1.     US 06.02.01
       As a borrower, I want to receive an accepted book by scanning the book ISBN 
       code to confirm I have borrowed it. Rationale: Convenient for the user.