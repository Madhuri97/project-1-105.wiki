
# About
Book page is the field where user can view the details about the book. When the users click on a book from the results of the search page, they will be taken to a book page,the book page consists of the details about the book title, author, publication year, ISBN number, and any reviews that users have left for the book on our website.

# Implementation
### Front-end:
* If we click link on search page then the user will be directed to my book page. In this I have implemented by using 
  bootstrap card.
* I have added the feature like to display the particular book image. When the user wants to view the particular book 
  details, the user will give the ISBN number then the user will be redirected to view the particular book details. 
* I have added the text space to review the book. I have also included background image for my book page and I also 
  created website icon to our website. 
* I have added logout button in the navbar. If user click on that user will redirect to home page.

### Server side:
* Created a route for book page, I have created an object for getting an ISBN number. Through the particular ISBN number 
  the book details will be displayed. 
* By entering ISBN number manually user will be redirected to the book page and displays the details like 
  Author,Title,ISBN number and Year about the book.

### Database Model:
* Used already created database for calling ISBN number in the book page.

