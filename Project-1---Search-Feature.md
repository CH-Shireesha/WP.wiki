Welcome to the Project1 wiki!
# OVERVIEW
In this project 1 we are creating a book review website where the user gets to review 5000 different books. The user can log in to the website and review the book. Once the user is logged in should be able to search the book through ISBN number, the title of the book, or the author of the book. In this search feature, the website should be able to find all the possible match result performed by the user. If there is no match found then it should display the message. 

# USER INTERFACE
When the user logged in will able to see Homepage which consists of a dropdown box through which the search type is given and below the dropdown box the search box is present where the user gives the search input. The Homepage also consists of a logout button through which the user can logout.

# IMPLEMENTATION
In the flask application file the search function is implemented when the user clicks on the search button. In search function, we filter the given input is present in the database through the search type given in the dropdown box. The filter result is irritated in the HTML file of the home page and the entire details such as ISBN, title and author of the searched book are displayed.

