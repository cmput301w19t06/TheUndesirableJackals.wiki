## **Plan:**
Shown below are all the functionalities that will be implemented in part 4 and 5 of the project. These are organized such that head functionalities need to be present before nested functionalities can be implemented. 
```diff
+ Functionalities due for part 4 are highlighted in green
- Functionalities due for part 5 are highlighted in red
```
## **Story Point:**
Each story has been assigned an estimated story point. A story point is a value between 1 and 10 relative to the amount of time, risk / uncertainty and complexity of the task. Roughly speaking a story that is assigned 2 will required twice the effort of a story assigned a 1.

## **Book Data:**
```diff
+ US 01.01.01 / Story Point: 2
+ As an owner, I want to add a book in my books, each denoted with a clear, 
+ suitable description (at least title, author, and ISBN). Rationale: Add books that
+ will be displayed for other users to see and borrow.

+    US 01.03.01 / Story Point: 1
+    As an owner or borrower, I want a book to have a status of one of: available, 
+    requested, accepted, or borrowed. Rationale: Shows the current status of the book
+    to other users.

-       US 06.01.01 / Story Point: 7
-      	As an owner, I want to hand over a book by scanning the book ISBN code 
-    	and denoting the book as borrowed. Rationale: Convenient for the user.

-    	US 07.02.01 / Story Point: 7
-    	As an owner, I want to receive a returned book by scanning the book ISBN 
-    	code to confirm I have it available. Rationale: Convenient for the user.

-       US 07.01.01 / Story Point: 7
-       As a borrower, I want to hand over a book I borrowed by scanning the book 
-       ISBN code to denote the book as available. Rationale: Convenient for the user.

-    	US 06.02.01 / Story Point: 7
-     	As a borrower, I want to receive an accepted book by scanning the book ISBN 
-       code to confirm I have borrowed it. Rationale: Convenient for the user.

+    US 01.06.01 / Story Point: 2
+    As an owner, I want to view and edit a book description in my books. Rationale:
+    Fixing mistakes or updating book info such as condition.

+    US 01.07.01 / Story Point: 2
+    As an owner, I want to delete a book in my books. Rationale: Remove books users 
+    no longer want to display or lend.

+    US 04.04.01 / Story Point: 3
+    As an owner, I want to view all the requests on one of my books. Rationale: Users
+    are able to see and accept requests.

-    	US 05.01.01 / Story Point: 2
-   	As an owner, I want to accept a request on one of my books. (Any other 
-       requests are declined.) Rationale: Users are able to lend books.

-    	US 05.02.01 / Story Point: 1
-	As an owner, I want to decline a request on one of my books. Rationale: User
-       is able to choose who to lend their books to or discard requests when there 
-       is more than one.

+    US 08.01.01 / Story Point: 4
+    As an owner, I want to optionally attach a photograph to a book of mine.
+    Rationale: show the condition of a book.

+       US 08.02.01 / Story Point: 2
+       As an owner, I want to delete any attached photograph for a book of mine.
+       Rationale: Do not show the condition of a book.

+       US 08.03.01 / Story Point: 2
+    	As an owner or borrower, I want to view any attached photograph for a book.
+       Rationale: Se the condition of a book.

+    US 01.02.01 / Story Point: 7
+    As an owner, I want the book description by scanning it off the book
+    (at least the ISBN). Rationale: Convenient for the user.
```

## **User Account:**
```diff
+  US 02.01.01 / Story Point: 2
+  As an owner or borrower, I want a profile with a unique username and 
+  contact information, to keep accounts and basic contact info specific to a user.

+    US 02.03.01 / Story Point: 4
+    As an owner or borrower, I want to retrieve and show the profile of a presented 
+    username so I can check contact and user info.

+    US 02.02.01 / Story Point: 2
+    As an owner or borrower, I want to edit the contact information in my profile
+    because things change and I want to keep my info updated.

+    US 09.01.01 / Story Point: 6
+    As an owner, I want to specify a geolocation on a map of where to receive a 
+    book when I accept a request on the book to show other users potential
+    safe meeting places.

+    US 01.05.01 / Story Point: 4
+    As an owner, I want to view a list of all my books, filtered by status 
+    so I can check which of my books have what status.

+    US 01.04.01 / Story Point: 5
+    As an owner, I want to view a list of all my books, and their descriptions, 
+    statuses, and current borrowers to check who borrowed the book and when, 
+    if the book should be returned, and just to read the description of my books.

-    US 04.03.01 / Story Point: 2
-    As an owner, I want to be notified of a request so I can give it attention
-    right away.

-    US 05.03.01 / Story Point: 2
-    As a borrower, I want to be notified of an accepted request so I can talk to  
-    the owner and set up a meeting place and time. 
```

## **Borrowing Books:**
```diff
+ US 03.02.01 / Story Point: 4
+ As a borrower, I want search results to show each book not currently accepted or 
+ borrowed with its description, owner username, and status so I know which books
+ I can currently borrow.

-    US 03.01.01 / Story Point: 6
-    As a borrower, I want to specify a set of keywords, and search for all books 
-    that are not currently accepted or borrowed whose description contains all the
-    keywords because it gives me the option to search for books that are I am
-    interested in.

-    US 04.01.01 / Story Point: 2
-    As a borrower, I want to request a book that is not currently accepted 
-    or borrowed because I would like the option to borrow an available book.

-    US 04.02.01 / Story Point: 3
-    As a borrower, I want to view a list of books I have requested, each book with 
-    its description, and owner username so I know what user I need to contact if 
-    the request is not answered, and so I know which books I requested duplicates of.

-    US 05.04.01 / Story Point: 3
-    As a borrower, I want to view a list of books I have requested that are accepted 
-    each book with its description, and owner username so I know the books 
-    the I am currently waiting to obtain and scan in.

-    US 06.03.01 / Story Point: 3
-    As a borrower, I want to view a list of books I am borrowing, each book with its
-    description and owner username, so I know what books I have and the person the books
-    belong to.


+    US 09.02.01 / Story Point: 6
+    As a borrower, I want to view the geolocation of where to receive a book I will
+    be borrowing so I know exactly where I need to pick up the book.

```

## **"wow" Factor:**
```diff
- wow Factor 1 / Story Point: 5
- As an owner or borrower, I want to be able to send messages to other users
- so I can communicate using the app for inquiries regarding books.

-    wow Factor 2 / Story Point: 2
-    As an owner or borrower, I want to be notified of new messages so I can
-    respond to the message as quickly as possible.

-    wow Factor 3 / Story Point: 3
-    As an owner or borrower, I want to view a list of all my conversations sorted 
-    from most recent to oldest so I can see all my message history and go back to
-    continue old conversations.

- wow Factor 4 / Story Point: 3
- As an owner or borrower, I want to be able to add other users to my friends list
- so I can have a list of people with similar interests.

-    wow Factor 5 / Story Point: 2
-    As an owner or borrower, I want to accept friend requests so I have the
-    option to be selective with the people added to my friends list.

-    wow Factor 6 / Story Point: 2
-    As an owner or borrower, I want to decline friend requests so I have the
-    option to be selective with the people added to my friends list.

-    wow Factor 7 / Story Point: 5
-    As an owner or borrower, I want to see friend recommendations on the basis of 
-    common books borrowed/owned, friends in common and search history because it 
-    give me the option to meet similar people and get new book recommendations.
```
