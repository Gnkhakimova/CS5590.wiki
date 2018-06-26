# ICP 7 - NodeJS and Mean Stack
### Task 1 - Add delete and update book functionality to the library.
[Source Code](https://github.com/Gnkhakimova/CS5590/tree/master/ICP7/Source/Web_Lesson7_SourceCode/UseCase/MEAN_Stack_App)  
Library website has ability to add, delete and update books. Calling deleteBook() by passing book id as a parameter and by calling deleteOne() functionality of mongoDB. If book was successfully deleted "Alert" will pop up.   
![](https://github.com/Gnkhakimova/CS5590/blob/master/ICP7/Documentation/1.JPG?raw=true)     
Deleting Test4 Book by passing Book ID   
![](https://github.com/Gnkhakimova/CS5590/blob/master/ICP7/Documentation/2.JPG?raw=true)  
Database is updated:    
![](https://github.com/Gnkhakimova/CS5590/blob/master/ICP7/Documentation/3.JPG?raw=true)  
In order to update a book creating new ObjectID which is book id, created new object with ISBN, bookName and authorName variables which are holding new value of the book. Passing book ID and newBook object to UpdateOne() functionality of monogDB to update existing book. If book was updated displaying alert saying that book was updated.  
Updating Book by Book ID:  
![](https://github.com/Gnkhakimova/CS5590/blob/master/ICP7/Documentation/4.JPG?raw=true)  
Book is updated in database:  
![](https://github.com/Gnkhakimova/CS5590/blob/master/ICP7/Documentation/5.JPG?raw=true)  
Added new book:   
![](https://github.com/Gnkhakimova/CS5590/blob/master/ICP7/Documentation/6.JPG?raw=true)  