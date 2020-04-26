## Design
*  On the book page, users should be able to submit their review. The review may be a rating on a scale of 1 to 5 along with text component where the user can write their opinion about the book.
* In addition to this, the previous reviews will also appear on the page.
* If the user has already reviewed and the book and trying to review the book again, error message will be displayed saying that "User has already reviewed the book".

## Implementation
* At the end of  the Book page, rating, review box along with the previous reviews of the books will be displayed.
* Created a review table with ISBN, user, rating, review.
* From Session we will get user, from search page we will get ISBN and when user submit his rating and review, we are collecting the data.
* We are filtering the data based on the ISBN and displaying the previous reviews in the book page.
* When the user submits his/her rating and review, it checks whether the user has already reviewed or not by filtering the data base based on the ISBN.
* If the user has already reviewed that particular book, he can not review the book. If he try to review the book, error message "User has already reviewed" will display on the screen.
* If he is reviewing for the first time, the data will be stored in the data base and his review will be displayed on the book page.
 


