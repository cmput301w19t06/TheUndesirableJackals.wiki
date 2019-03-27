### Table of Contents

1. [Login Activity](#1-login-activity)

2. [Main Home View](#2-main-home-view)

3. [Additional Menu](#3-additional-menu)

4. [Adding And Deleting Books In My Books](#4-adding-and-deleting-books-in-my-books)

5. [Searching](#5-searching)

6. [Requesting Books](#6-requesting-books)

7. [Returning Books](#7-returning-books)

8. [Messaging and Managing Friends](#8-Messaging-and-Managing-Friends)

9. [Use Cases](#9-Use-Cases)

## Full Storyboard
![](https://github.com/cmput301w19t06/TheUndesirableJackals/blob/master/docs/MockupsAndStoryBoards/MockupAndStoryBoard-FullDiagram.png)

## 1. Login Activity

[Back to top](#table-of-contents)

![Login Activity Image](https://github.com/cmput301w19t06/TheUndesirableJackals/blob/master/docs/MockupsAndStoryBoards/MockupAndStoryBoard-LoginActivity.jpg)

**1.1 Initial startup/login**

* The first view a user will see when the app launched
* Prompts the user to enter valid credentials

**1.2 Sign up**

* Walks users through the sign up process
* User must enter a unique username and email, password and phone number

## 2. Main Home View
[Back to top](#table-of-contents)

![Main Home View  Image](https://github.com/cmput301w19t06/TheUndesirableJackals/blob/master/docs/MockupsAndStoryBoards/MockupAndStoryBoard-MainHomeView.jpg)

**2.1 My Books tab**

* List and access to every book user has inputted
* Ability to view more details of a specific book
* Ability to add another book
* Ability to search by books by keywords
* Ability to filter books by status

**2.2 Library tab**

* List view of every book currently available
* Ability to search by keywords
* Ability to view more details on book

**2.3 Borrowed tab**

* List view of books User is currently borrowing
* Ability to search books by keywords
* Ability to view more details on book

## 3. Additional Menu
[Back to top](#table-of-contents)

![](https://github.com/cmput301w19t06/TheUndesirableJackals/blob/master/docs/MockupsAndStoryBoards/MockupAndStoryBoard-Additional%20MenuVIew.png)

**3.1 Profile**
* Stores user contact information
* A user can edit this information

**3.2 Notifications**
* Notifies a user about an accepted or a declined request
* A user tabs on it, then a message is displayed to them

**3.3 Borrow Requests**
* Shows the status of a list of books a user requested 

**3.4 Lend Requests**
* Shows a list of user's books requested by other users

**3.5 Friends List**
* List view of Friends
* List view of Suggested Friends
* Ability to access Friends profiles


## 4. Adding and Deleting books in My Books
[Back to top](#table-of-contents)

![](https://github.com/cmput301w19t06/TheUndesirableJackals/blob/master/docs/MockupsAndStoryBoards/MockupAndStoryBoard-Adding%26DeletingBooks.png)

**4.1 My Books Tab**
* Shows A list of books a user owns
* A message is displayed if a user doesn't own books or deleted all of their books
* User Tabs the floating add button to add books

**4.2 Scan**
* A user is allowed to scan a book's ISBN

**4.3 ISBN Generated**
* When a user scans a book the ISBN is generated
* The user can add the additional information manually

**4.4 Add A New Book Manually**
* Allows a user to add a new book by typing

**4.5 Submitting**
* Shows the information the owner typed before hitting the submission button

**4.6 User Owned Book List**
* Shows books that are added on the owner's book list

**4.7 Tab To Edit**
* Allows a user to edit a book on their list
* User can change information about the book
* User can also delete a book

**4.8 Editing**
* Shows a book in edit view

**4.9 Deleted The Book Entry**
* User is Prompt to a message indicating there are no current books 



## 5. Searching
[Back to top](#table-of-contents)

![](https://github.com/cmput301w19t06/TheUndesirableJackals/blob/master/docs/MockupsAndStoryBoards/MockupAndStoryBoard-Searchviews)

**5.1.1 My Books Keyboard**

* Keyboard Appears
* Prompts for keyword(s) input by User

**5.1.2 My Books tab Search Results**

* List view of User's books containing keyword(s)
* Ability to view more details on book

**5.2.1 Library tab Keyboard**

* Keyboard Appears
* Prompts for keyword(s) input by User

**5.2.2 Library tab Search Results**

* List view of available books containing keyword(s)
* Ability to view more details on book

**5.3.1 Borrowed tab Keyboard**

* Keyboard Appears
* Prompts for keyword(s) input by User

**5.3.2 Borrowed tab Search Results**

* List view of borrowed books by User containing keyword(s)
* Ability to view more details on book

**5.4.1 My Books Status filter**

* Menu appears
* Prompts user for filter choice

**5.4.2 My Books tab filtered results**

* List view of books fitting filter chosen
* Ability to view more details on book

## 6. Requesting Books
[Back to top](#table-of-contents)

![Requesting](https://github.com/cmput301w19t06/TheUndesirableJackals/blob/master/docs/MockupsAndStoryBoards/MockupAndStoryBoard-Requesting.jpg)

**6.1 (Borrower's Point of view)**
* 6.1.1 shows an available book in the library
* 6.1.2 displays the book view of the available book, showing relevant information about the book
* 6.1.3 shows a quick message to let the borrower know that the request has been sent to the owner of the book. 

**6.2 (Owner's Point of view)**
* 6.2.1 shows a notification for the newly sent requests
* 6.2.2 shows where the notification is coming from
* 6.2.3 displays all the book pending for lend request
* 6.2.4 based on book title, this view displays all the request on the selected book
* 6.2.5 once the a book request has been accepted the owner is then prompted to set a meet location for book hand off
* 6.2.6 shows a quick message to let the borrower know that the request has been accepted and the borrower has been notified

![Requesting2](https://github.com/cmput301w19t06/TheUndesirableJackals/blob/master/docs/MockupsAndStoryBoards/MockupAndStoryBoard-Requesting2.jpg)

**6.3 (Book hand off owner's perspective)**
* 6.3.1 From the "My Books" list, the owner will select a book that has been accepted for borrowing.
* 6.3.2 The owner then selects the book to be handed off. This view shows information about the book, its borrower, and the hand off button.
* 6.3.3 ISBN scanner. Scanning the book on this view will indicate that the owner is about to hand of the book.
* 6.3.4 After scanning the book, the book status will be changed to borrowed and a quick message will show about the action that has been done.

**6.3 (Book hand off borrower's perspective)**
* 6.3.1 Borrower checks borrowed books tab to see the accepted book to be borrowed
* 6.3.2 Borrower selects the book and book information will be shown
* 6.3.3 Once the borrower pushes the receive button, they will be prompted to scan the ISBN of the book to ensure that the borrower has received the book
* 6.3.4 Book has been scanned and book status will be changed to borrowed
## 7. Returning Books
[Back to top](#table-of-contents)

![mockupandstoryboard-returning](https://user-images.githubusercontent.com/38965572/52883347-d6dffd80-3127-11e9-9731-957a8f9f48d2.png)

**7.1.1 Borrowed Book View**

* Book information displayed
* Ability to return book

**7.1.2 Book Return View**

*Prompt User to scan ISBN
*Prompt User to rate the Book Lender

**7.1.3 Book Return Confirmation**

* Confirms that the book was returned

**7.2.1 Lent Book View**

* Book information displayed
* Ability to receive book

**7.2.2 Book Receive View**

*Prompt User to scan ISBN
*Prompt User to rate the Book Borrower

**7.1.3 Book Receive Confirmation**

* Confirms that the book was received

**7.2.4 Set Pick up Location**

* Owner sets up pick up location

**7.2.5 Notify Borrower**

* Borrower is notified about the pick up location

## 8. Messaging and Managing Friends
[Back to top](#table-of-contents)

![](https://github.com/cmput301w19t06/TheUndesirableJackals/blob/master/docs/MockupsAndStoryBoards/MockupAndStoryBoard-MessagingFriends.png)

**8.1 Friend Profile**

* Display Friend profile (Username, rating, contact info)
* Ability to message Friend
* Ability to unfriend Friend

**8.2 Friend Messaging**

* List view of previous sent messages
* Ability to send new message

**8.3 Suggested Friend Profile***

* Display suggested Friend profile (Username, rating, contact info)
* Ability to message suggested Friend
* Ability to friend suggested Friend

## 9. Use Cases
[Back to top](#table-of-contents)
![](https://github.com/cmput301w19t06/TheUndesirableJackals/blob/master/docs/MockupsAndStoryBoards/use%20case.png)