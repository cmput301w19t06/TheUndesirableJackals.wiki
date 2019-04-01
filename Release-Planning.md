# # 
## **Story Point:**
Each story has been assigned an estimated story point. A story point is a value between 1 and 10 relative to the amount of time, risk / uncertainty and complexity of the task. Roughly speaking a story that is assigned 2 will required twice the effort of a story assigned a 1.



# Project part 4

## **Work Distribution:**

### Devon - Database Management

*     static method
      CreateAccountDB(String userName,String password,String email,String phoneNumber)
      Check the userName is unique
      Given the parameters create an object of User class 
      Write the new object
      return the new object

*     static method
      LogInDB(String userName)
      read and return the object User containing userName

*     static method
      SearchForUserDB(String userName)
      read and return the atribute contactInformation from object User containing 
      userName

*     static method
      AvailableBooks()
      Scans all the books on the database
      Return list of books not currently accepted or borrowed

*     set methods for User class
      Implement code in User class that modify the atributes and write those changes on 
      the database
      
      setEmail(String newEmail)
      contactInformation.setEmail(String newEmail)
      and write the changes

      setPhoneNumber(String newEmail)
      contactInformation.setPhoneNumber(String newPhoneNumber)
      and write the changes

      addOwnedBook(Book newBook)
      ownedBooks.addBook(Book newBook)
      and write the changes

      deleteOwnedBook(Book book)
      ownedBooks.deleteBook(Book book)
      and write the changes

*     set methods for Book class
      Just add code to write the changes on the database

      setTitle(String newTitle)
      setAuthor(String newAuthor) 
      setISBN(String newISBN)
      addImage(Image image)
      deleteImage(Image image)
      

### Art and Felipe - Intermediate Functions and Testing

*     static method
      CreateAccount()
      Retrieve userName, password, email and phoneNumber from user's input 
      Call CreateAccountDB() 

*     static method
      LogIn()
      Retrieve user name and password from user's input
      Calls LogInDB() to get the User object containing that user name 
      Check the password is correct

*     static method 
      AddBook()
      Retrieve title, author, isbn and owner from user's input 
      Create an object Book with the information
      Call addOwnedBook()

*     static method
      SetBookDescription()
      Retrieve changes to title, author, isbn, and/or image 
      call the respective set method(s) from class Book to make the changes

*     get methods of User class
      Get the info from User object obtained in LogIn() (goes here since there is no 
      need to do more reads from the database)

      getOwnedBooks()
      Return ownedBooks.getBooks()

*     get methods of Book class
      
      getImage()

*     static method
      BooksStatus()
      Call getOwnedBooks()
      Return a list filtered by status

*     static method
      Bookrequest(Book book)
      Get atribute borrowRequests from user
      Return a list of borrow requests that contain book

*     static method
      BooksInformation()
      Call getOwnedBooks()
      Return a list containing descriptions, statuses, and current borrowers of owned 
      books
      
*     Write test cases for all methods implemented in part 4
      
### Kaya and Mohamed - UI

*     Activities and xml files:
      LogIn
      MainHomeView
      AditionalMenu
      Adding and Deleting Books

**Each of the user stories below will need to be complete before project part 4 is due, and will be prioritized in descending order of Story Point value.**


## Books:

### US 01.01.01 / Story Point: 2
**Story:**\
As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN) beacuse I want to add books that other users can see and borrow.

### US 01.03.01 / Story Point: 1
**Story:**\
As an owner or borrower, I want a book to have a status of one of: available, requested, accepted, or borrowed so that I know the current status of my, or other people's books.

### US 01.06.01 / Story Point: 2
**Story:**\
As an owner, I want to view and edit a book description in my books which allows me to fix mistakes or updating book info such as condition.

### US 01.07.01 / Story Point: 2
**Story:**\
As an owner, I want to delete a book in my books so I can choose to no longer display or lend one of my books.

### US 04.04.01 / Story Point: 3
**Story:**\
As an owner, I want to view all the requests on one of my books so I can choose which requests or borrowers to accept or deny.

### US 04.04.01 / Story Point: 3
**Story:**\
As an owner, I want to view all the requests on one of my books so I can choose which requests or borrowers to accept or deny.

### US 08.01.01 / Story Point: 4
**Story:**\
As an owner, I want to optionally attach a photograph to a book of mine so I can track the condition of a book.

### US 08.02.01 / Story Point: 2
**Story:**\
As an owner, I want to delete any attached photograph for a book of mine so I can update the condition of a book by removing old photos.

### US 08.03.01 / Story Point: 2
**Story:**\
As an owner or borrower, I want to view any attached photograph for a book so I can see the condition of a book.

### US 01.02.01 / Story Point: 7
**Story:**\
As an owner, I want the book description by scanning it off the book (at least the ISBN) because it is quick, convenient, and more accurate.


## User Profile:

### US 02.01.01 / Story Point: 2
**Story:**\
As an owner or borrower, I want a profile with a unique username and contact information, to keep accounts and basic contact info specific to a user.

### US 02.03.01 / Story Point: 4
**Story:**\
As an owner or borrower, I want to retrieve and show the profile of a presented username so I can check contact and user info.

### US 02.02.01 / Story Point: 2
**Story:**\
As an owner or borrower, I want to edit the contact information in my profile because things change and I want to keep my info updated.

### US 09.01.01 / Story Point: 6
**Story:**\
As an owner, I want to specify a geolocation on a map of where to receive a book when I accept a request on the book to show other users potential safe meeting places.

### US 01.05.01 / Story Point: 4
**Story:**\
As an owner, I want to view a list of all my books, filtered by status so I can check which of my books have what status.

### US 01.04.01 / Story Point: 5
**Story:**\
As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers to check who borrowed the book and when, if the book should be returned, and just to read the description of my books.


## Borrowing Books:

### US 03.02.01 / Story Point: 4
**Story:**\
As a borrower, I want search results to show each book not currently accepted or borrowed with its description, owner username, and status so I know which books I can currently borrow.

### US 09.02.01 / Story Point: 6
**Story:**\
As a borrower, I want to view the geolocation of where to receive a book I will be borrowing so I know exactly where I need to pick up the book.



# Project Part 5

## Tentative Workload Distribution:

### Devon - Database Management
```
	Implement ISBN scan in create a book acivity
	Implement ISBN scan for handing off and returning a book
	Save and retrieve photos
	Save and retrieve requests
	Request notifications
	Save and retrieve messages
	Message notification
	Save and retrieve a friend list
	Save and retrieve favorite books
```

### Art & Felipe - Intermediate Functions and Testing
```
	Implement Google Books API to retrieve book descriptions
	Set and edit photos
	Set a pick up location when accepting a request
	Display requests and their status 
	Display accepted and borrowed books
	Result filtering by key word, author etc.
	Display messages 
	Send friend requests
	Accept friend requests
	Display users with common interests as suggested friends
	Display favorite books
	Add UI tests
	Update unit tests
```

### Kaya & Mohammed - UI
```
        Implement the following activities:
	Create a book (with ISBN scan support)
	Display book info (with photo display support)
	Accept and decline requests
	Implement borrowed books fragment 
	Display geolocation of an accepted pick up request
	Messages
	Friend list and friend requests 
	Favorite books
```


**Each of the user stories below will need to be complete before project part 5 is due, and will be prioritized in descending order of Story Point value.**

### WOW factor not implemented
```
        Suggested friends based on book interest
        Categorizing books based on genre
```


## Books:

### US 06.01.01 / Story Point: 7
**Story:**\
As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed since that is convenient and robust.

### US 07.02.01 / Story Point: 7
**Story:**\
As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available since that is convenient and robust.

### US 07.01.01 / Story Point: 7
**Story:**\
As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available because it confirms I handed it back.

### US 06.02.01 / Story Point: 7
**Story:**\
As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it since it is convenient.


## User Profile:

### US 05.01.01 / Story Point: 2
**Story:**\
As an owner, I want to accept a request on one of my books. (Any other requests are declined.) so that I am able to lend books intuitively.

### US 05.02.01 / Story Point: 1
**Story:**\
As an owner, I want to decline a request on one of my books, so I can to choose who to lend my books to or discard requests when there are more than one.

### US 04.03.01 / Story Point: 2
**Story:**\
As an owner, I want to be notified of a request so I can give it attention right away.

### US 05.03.01 / Story Point: 2
**Story:**\
As a borrower, I want to be notified of an accepted request so I can talk to the owner and set up a meeting place and time. 

### US 04.02.01 / Story Point: 3
**Story:**\
As a borrower, I want to view a list of books I have requested, each book with its description, and owner username so I know what user I need to contact if the request is not answered, and so I know which books I requested duplicates of.

### US 05.04.01 / Story Point: 3
**Story:**\
As a borrower, I want to view a list of books I have requested that are accepted each book with its description, and owner username so I know the books the I am currently waiting to obtain and scan in.

### US 06.03.01 / Story Point: 3
**Story:**\
As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username, so I know what books I have and the person the books belong to.


## Borrowing Books:

### US 03.01.01 / Story Point: 6
**Story:**\
As a borrower, I want to specify a set of keywords, and search for all books that are not currently accepted or borrowed whose description contains all the keywords because it gives me the option to search for books that are I am interested in.

### US 04.01.01 / Story Point: 2
**Story:**\
As a borrower, I want to request a book that is not currently accepted or borrowed because I would like the option to borrow an available book.

### US 09.02.01 / Story Point: 6
**Story:**\
As a borrower, I want to view the geolocation of where to receive a book I will be borrowing so I know exactly where I need to pick up the book.


## wow Factor:

### wow Factor 1 / Story Point: 5
**Story:**\
As an owner or borrower, I want to be able to send messages to other users so I can communicate using the app for inquiries regarding books.

### wow Factor 2 / Story Point: 2
**Story:**\
As an owner or borrower, I want to be notified of new messages so I can respond to the message as quickly as possible.

### wow Factor 3 / Story Point: 3
**Story:**\
As an owner or borrower, I want to view a list of all my conversations sorted from most recent to oldest so I can see all my message history and go back to continue old conversations.

### wow Factor 4 / Story Point: 3
**Story:**\
As a user I want to add other users as friends so I can easily find users that I'm acquainted with

### wow Factor 5 / Story Point: 3
**Story:**\
As a user I want to see recommended potential friends on the basis of common interests so that it is easy to find like minded individuals

### wow Factor 6 / Story Point: 3
**Story:**\
As a user I want to have a list of my favourite books so other users can see what I am interested in

### wow Factor 7 / Story Point: 3
**Story:**\
As a user I want to categorize books by genre so I can easily find books that I'm interested in