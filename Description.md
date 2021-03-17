# State of System

This is a fully functional Address Book GUI application. Address entries are retrieved from a database and shown in a scrollable window. During the initial load of the application, a Display button is rendered, which when clicked, displays all the address entries and a Find entry section. There is an Add button that shows a dialog for a user to add a new entry. There is also an Update button that lets the user modify a single address entry's data. Finally, a Remove button allows user to delete an address entry from the list.

The Find entry section allows the user to search for an entry by last name that starts with what the user has entered.

# List of Classes

Address: Instance of a user's address (contains street, city, state and zip)

AddressEntry: Instance of a single address entry containing all user information

Name: Instance of a user's name (contains first and last name)

AddEntryForm: GUI class that renders a form where user can add a new address entry

AddressBookApplicationGUI: Main GUI class that runs the application

ContactScrollPane: GUI class that displays all the address entries from the database

FindEntryPanel: GUI class that displays the search result for finding an entry by last name

AddressBook: Instance of a collection of AddressEntry objects. We are using a Vector class to store the AddressEntries since we require a dynamic size array and Vectors work well with JScrollPanes.  

AddressBookApplication: Main address book application that prints out data to terminal

Menu: Holdover class from Project 1 that prompts user for user info in the terminal

# Scrum Board
![Scrum Board 1](http://csweb01.csueastbay.edu/~bc9762/assets/images/ScrumBoard.png)
![Scrum Board 2](http://csweb01.csueastbay.edu/~bc9762/assets/images/ScrumBoard%202.png)
![Scrum Board 3](http://csweb01.csueastbay.edu/~bc9762/assets/images/ScrumBoard%203.png)