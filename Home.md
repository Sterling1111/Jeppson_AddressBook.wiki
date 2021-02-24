# Description
## State of System 
All classes in the project which directly implement the project work as the directions require. The test classes which required a comparison of output to verify their correctness had a problem. The assertEquals method would fail but when I looked at the difference they were identical. The fix was to replace a seemingly random number of /n with /r/n(Some operating specific problem). Unless there is a solution to this problem testing functions by comparing a text output is not practical. It may also explain if the tests fail when run on another computer although they work on mine. 
## List of Classes 
The project contains the following classes(excluding test classes): AddressEntry, AddressBook, AddressBookApplication, and Menu. The purpose of the AddressEntry class is to contain the fields that is needed to represent an entry in an address book, namely, first name, last name, street, city, state, zip, phone number and email address. The class contains one getter and one setter for each of these fields as well as two constructors. One which initializes the fields to the values passed to it and one which initializes the fields to the default values of the data types. The purpose of Menu class is to prompt the user to enter in data to initialize an AddressEntry object and to prompt the user to enter selections to commands which operate on an AddressBook object. The class has no constructor because all class methods are static and the class is not meant to be instantiated. The class also contains a methods which calls all of its data AddressEntry field prompt methods and returns an instance of an AddressEntry initialized with the users input. The purpose of the AddressBook class is to store a series of AddressEntry objects and provide the methods necessary to add, remove, and query the entries it contains. The data structure selected for this task was a TreeMap<String, TreeSet<AddressEntry>>. These data structure were selected because they both provide efficient lookups, deletions, and insertions O(log n). They also sort the data entered by the key value. In this case the key value is the last name. Let n be the number of entries in the total AddressBook and let m be the entries in a particular TreeMap node which contains a TreeSet. The efficiencies of the main functions of the AddressBook using this data structure are as follows: loading: O(n log n log m), addition: O(log n log m), removal: O(m log n), find O(m log n), and listing: O(n). 
# JavaDoc URL
http://csweb01.csueastbay.edu/~zp7624/package-summary.html
# UML/Design
https://drive.google.com/drive/folders/1olSlsouSV8N6LIiT17Dh762ds-lzXC2c?usp=sharing
![](https://github.com/Sterling1111/Jeppson_AddressBook/blob/master/CS401Project1UML.png)
# Working Screenshots
https://drive.google.com/drive/folders/1olSlsouSV8N6LIiT17Dh762ds-lzXC2c?usp=sharing
## Reading in Entries from a File
![](https://github.com/Sterling1111/Jeppson_AddressBook/blob/master/AddressBookScreenShot.png)
![](https://github.com/Sterling1111/Jeppson_AddressBook/blob/master/AddressBookScreenShot2.png)
## Addition of an Entry by the User
![](https://github.com/Sterling1111/Jeppson_AddressBook/blob/master/AddressBookScreenShot3.png)
![](https://github.com/Sterling1111/Jeppson_AddressBook/blob/master/AddressBookScreenShot4.png)
## Removal of an Entry by the User
![](https://github.com/Sterling1111/Jeppson_AddressBook/blob/master/AddressBookScreenShot5.png)
## Finding of an Entry by the User
![](https://github.com/Sterling1111/Jeppson_AddressBook/blob/master/AddressBookScreenShot6.png)
# Commit History
![](https://github.com/Sterling1111/Jeppson_AddressBook/blob/master/githubCommitHistory.png)
# Code Tree
![](https://github.com/Sterling1111/Jeppson_AddressBook/blob/master/codeTree.png)
# Demonstrate Project
https://youtu.be/50smrMqK-nU
