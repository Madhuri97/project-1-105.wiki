Once a user has logged in, they should be taken to a page where they can search for a book. Users should be able to type in the ISBN number of a book, the title of a book, or the author of a book. After performing the search, our website should display a list of possible matching results, or some sort of message if there were no matches. If the user typed in only part of a title, ISBN, or author name, our search page should find matches for those as well.
# Implementation
* Designing UI with a search bar and nav-bar with logout
* Linked logout to the message which should be displayed on the Registration page.
* Creating a route in searchapp.py for the search page
* Created a session for a user to display the user on my search page navbar
* The method is POST then it will go for search by querying the books data by importing database file. In the query, I have used Or_ for the title, ISBN and author-name
* I also used like operator for the partial search for retrieving the data.
* Checked validation if the searched string is not there or not given any searching elements.
* Added background image and the scroll bar to the table in search page
