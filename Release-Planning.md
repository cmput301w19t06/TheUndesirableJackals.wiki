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
+  contact information. Rationale: Unique accounts and basic contact info to display.

+    US 02.03.01 / Story Point: 4
+    As an owner or borrower, I want to retrieve and show the profile of a presented 
+    username. Rationale: Check contact info.

+    US 02.02.01 / Story Point: 2
+    As an owner or borrower, I want to edit the contact information in my profile.
+    US 09.01.01. Rationale: Update info.

+    US 09.01.01 / Story Point: 6
+    As an owner, I want to specify a geo location on a map of where to receive a 
+    book when I accept a request on the book. Rationale: Show other users potential
+    meeting places.

+    US 01.05.01 / Story Point: 4
+    As an owner, I want to view a list of all my books, filtered by status. 
+    Rationale: Check current status of books.

+    US 01.04.01 / Story Point: 5
+    As an owner, I want to view a list of all my books, and their descriptions, 
+    statuses, and current borrowers. Rationale: Check current status and info of 
+    user's books.

-    US 04.03.01 / Story Point: 2
-    As an owner, I want to be notified of a request. Rationale: Display requests 
-    so the user acts on other user's actions.

-    US 05.03.01 / Story Point: 2
-    As a borrower, I want to be notified of an accepted request. Rationale: Display 
-    requests so the user acts on other user's actions. 
```

## **Borrowing Books:**
```diff
+ US 03.02.01 / Story Point: 4
+ As a borrower, I want search results to show each book not currently accepted or 
+ borrowed with its description, owner username, and status. Rationale: Displays books
+ the user can currently borrow.

-    US 03.01.01 / Story Point: 6
-    As a borrower, I want to specify a set of keywords, and search for all books 
-    that are not currently accepted or borrowed whose description contains all the
-    keywords. Rationale: Gives the user options to search for books they are 
-    interested in.

-    US 04.01.01 / Story Point: 2
-    As a borrower, I want to request a book that is not currently accepted 
-    or borrowed. Rationale: Gives the user the option to borrow a book.

-    US 04.02.01 / Story Point: 3
-    As a borrower, I want to view a list of books I have requested, each book with 
-    its description, and owner username. Rationale: Displays the books the user 
-    have requested so they know what user they need to potentially contact if 
-    the request is not answered.

-    US 05.04.01 / Story Point: 3
-    As a borrower, I want to view a list of books I have requested that are accepted 
-    each book with its description, and owner username. Rationale: Show the books 
-    the user is going to obtain and is currently waiting to get.

-    US 06.03.01 / Story Point: 3
-    As a borrower, I want to view a list of books I am borrowing, each book with its
-    description and owner username. Rationale: Shows the user the books they are 
-    currently holding.

+    US 09.02.01 / Story Point: 6
+    As a borrower, I want to view the geo location of where to receive a book I will
+    be borrowing. Rationale: Gives the user an idea of where they need to pick up 
+    the book.

```

## **"wow" Factor:**
```diff
- wow Factor 1 / Story Point: 5
- As an owner or borrower, I want to be able to send text messages to other users.
- rationale: Option to communicate through the app for enquires regarding books.

-    wow Factor 2 / Story Point: 2
-    As an owner or borrower, I want to be notified of new messages. Rationale:
-    Display new messages to users so they can respond as quickly as they can.

-    wow Factor 3 / Story Point: 3
-    As an owner or borrower, I want to view a list of all my conversations sorted 
-    from most recent to oldest. Rationale: Able to see all message history and 
-    continue conversations.

- wow Factor 4 / Story Point: 3
- As an owner or borrower, I want to be able to add other users to my friendlist.
- Rationale: Have a list of people of interest.

-    wow Factor 5 / Story Point: 2
-    As an owner or borrower, I want to accept friend requests. Rationale: Gives the
-    option to be selective with the people added to the friend list. 

-    wow Factor 6 / Story Point: 2
-    As an owner or borrower, I want to decline friend requests. Rationale: Gives the
-    option to be selective with the people added to the friend list.

-    wow Factor 7 / Story Point: 5
-    As an owner or borrower, I want to see friend recomendations on the basis of 
-    common books borrowed/owned, friends in common and search history. Rationale: 
-    Give the users the option to meet new people.
```
