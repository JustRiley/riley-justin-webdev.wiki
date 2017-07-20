	I read a number of books, and I want a way to keep track of how many I have read, and ones that I want to read. I currently have a stack of books that I have read, and plan on reading. However it is not always practical to have a physical record of these things. Whenever I move, I end up donating a majority of the books so I don't have to move the extra weight, I also lend books from the library or from friends. In all of these cases I don't have a good way to keep track of them. So this project will hopefully provide a solution to that problem. This will utilize Google's Books API, primarily using ISBN's to identify and track the books.   

Domain Objects:
•	Book
	Relationships:
1.	Many books can be in a read list/wish list
2.	Book can 1 or more authors
  
•	Already read list (Recommended list)
	Relationships:
1.	Read list can contain several books
2.	Read list can contain several authors
  
•	Want to read list (Wish list)
	Relationships:
1.	Wish list can contain many books
2.	Wish list can have multiple authors
  
•	Author
	Relationships:
1.	Author can write many books
2.	Author can be in many wish lists

User types:
•	Independent reader
 
Use cases/Goals:
1.	Keep track of books read
2.	List books that they want to read
3.	Find recommendations for books they want to read 

Relations with other users:
1.	Can follow other readers to see what they read
2.	Can give recommendations to others
 
		Relations with domain objects:
1.	Reader can have a read list
2.	Reader can have a wish list 

•	Teacher 

Use cases/Goals:
1.	Create a list of books for a class
2.	Keep track of student's reading progress
3.	See other teacher's reading lists 


Relations with other users:
1.	Can create a class of multiple students
2.	Can follow other teachers
		Relations with domain objects:
1.	Can have a to read list with many books
2.	Can have a bonus reading/wish list with many books/authors 

•	Student
Use cases/Goals:
1.	Provide motivation to continue reading
2.	Competition without class to read the most
3.	Find recommendations based on other student's choices 

	Relations with other users:
1.	Can be a student of a teacher
2.	Can follow other students 


	Relationship with domain objects:
1.	Have a list of books to read
2.	Have a list of books already read
