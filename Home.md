A.2) List of Classes: with brief description of purpose, discuss any data structures/algorithms used their efficiency in relation to the main operations of our menu - loading, addition, removal, find, listing, saving. Use O(n) terminology where n is the number of entries.

Section A: Description
A.1) State of the System: The system works to the specifications that are given. A user can choose from a list on the main menu the action they which to take which includes adding entries from an outside file, adding a new entry, removing an entry, find a specific entry, and listing all entries. There is also the option to end the program from that menu. The saving of all the entries does not persist between runs of the program but while the program is running all entered entries, whether from an outside file or from the user directly are stored in a list that is sorted by the contact's last name. 
 
A.2) List of Classes: 
AddressBookApplication(): The class that holds the main function which calls the menu on the running of the program.

AddressBook(): 

Menu():

AddressEntry():


Section B: JavaDoc URL: Posting of JavaDoc code to your server account. Turn in URL to website. Every class, its variables and methods MUST be documented/described --not just listed.

Section C: UML/Design contains the following.
C.1) UML Class Hierarchy Diagram: showing Hierarchy and Cardinality and Object Associations for this project.

Section D: Working Screenshots:
C:\Users\nsouz\.jdks\openjdk-21.0.2\bin\java.exe "-javaagent:C:\Program Files\JetBrains\IntelliJ IDEA 2023.2.5\lib\idea_rt.jar=55108:C:\Program Files\JetBrains\IntelliJ IDEA 2023.2.5\bin" -Dfile.encoding=UTF-8 -Dsun.stdout.encoding=UTF-8 -Dsun.stderr.encoding=UTF-8 -classpath C:\Users\nsouz\IdeaProjects\Souza_AddressBook\out\production\Souza_AddressBook;C:\Users\nsouz\.m2\repository\junit\junit\4.13.1\junit-4.13.1.jar;C:\Users\nsouz\.m2\repository\org\hamcrest\hamcrest-core\1.3\hamcrest-core-1.3.jar;C:\Users\nsouz\.m2\repository\org\junit\jupiter\junit-jupiter\5.8.1\junit-jupiter-5.8.1.jar;C:\Users\nsouz\.m2\repository\org\junit\jupiter\junit-jupiter-api\5.8.1\junit-jupiter-api-5.8.1.jar;C:\Users\nsouz\.m2\repository\org\opentest4j\opentest4j\1.2.0\opentest4j-1.2.0.jar;C:\Users\nsouz\.m2\repository\org\junit\platform\junit-platform-commons\1.8.1\junit-platform-commons-1.8.1.jar;C:\Users\nsouz\.m2\repository\org\apiguardian\apiguardian-api\1.1.2\apiguardian-api-1.1.2.jar;C:\Users\nsouz\.m2\repository\org\junit\jupiter\junit-jupiter-params\5.8.1\junit-jupiter-params-5.8.1.jar;C:\Users\nsouz\.m2\repository\org\junit\jupiter\junit-jupiter-engine\5.8.1\junit-jupiter-engine-5.8.1.jar;C:\Users\nsouz\.m2\repository\org\junit\platform\junit-platform-engine\1.8.1\junit-platform-engine-1.8.1.jar AddressBook.AddressBookApplication
---------------------
Main Menu
a) Load From File
b) Add New Entry
c) Remove Entry
d) Find Entry
e) List of Entries
f) Quit
---------------------
a
Enter Name of File You Wish to Import:
test.txt
---------------------
Main Menu
a) Load From File
b) Add New Entry
c) Remove Entry
d) Find Entry
e) List of Entries
f) Quit
---------------------
e
1: Abob Last Abob
A Street
The City,BB 12346
Abob@gmail.com
925-555-5556

2: Bob Last Bob
The Street
A City,AA 12345
Bob@gmail.com
925-555-5555

3: Larry Last Larry
Some Street
A City,QQ 25896
Larry@gmail.com
925-555-5555

4: OPaul Last OPaul
Some Street
A City,QQ 14789
OPaul@gmail.com
925-555-5555

5: Paul Last Paul
Some Street
A City,QQ 12456
Paul@gmail.com
925-555-5555

6: Ybob Last Ybob
Some Street
A City,QQ 45698
Ybob@gmail.com
925-555-5555

---------------------
Main Menu
a) Load From File
b) Add New Entry
c) Remove Entry
d) Find Entry
e) List of Entries
f) Quit
---------------------
b
First Name: 
Test
Last Name: 
Test
Street Name: 
TEst
City Name: 
Test
State: 
Test
Phone Number: 
Test
Email: 
Test
Zip Code: 
12345
---------------------
Main Menu
a) Load From File
b) Add New Entry
c) Remove Entry
d) Find Entry
e) List of Entries
f) Quit
---------------------
e
1: Abob Last Abob
A Street
The City,BB 12346
Abob@gmail.com
925-555-5556

2: Bob Last Bob
The Street
A City,AA 12345
Bob@gmail.com
925-555-5555

3: Larry Last Larry
Some Street
A City,QQ 25896
Larry@gmail.com
925-555-5555

4: OPaul Last OPaul
Some Street
A City,QQ 14789
OPaul@gmail.com
925-555-5555

5: Paul Last Paul
Some Street
A City,QQ 12456
Paul@gmail.com
925-555-5555

6: Ybob Last Ybob
Some Street
A City,QQ 45698
Ybob@gmail.com
925-555-5555

7: Test Test
TEst
Test,Test 12345
Test
Test

---------------------
Main Menu
a) Load From File
b) Add New Entry
c) Remove Entry
d) Find Entry
e) List of Entries
f) Quit
---------------------
c
Enter the Last Name of the contact you wish to remove:
bob
These Entries have been found:

1:Abob Last Abob
A Street
The City,BB 12346
Abob@gmail.com
925-555-5556

2:Bob Last Bob
The Street
A City,AA 12345
Bob@gmail.com
925-555-5555

3:Ybob Last Ybob
Some Street
A City,QQ 45698
Ybob@gmail.com
925-555-5555

Enter the Number of the Entry you wish to remove:
2
Enter 'y' to confirm or 'n' to return to the main menu
y
---------------------
Main Menu
a) Load From File
b) Add New Entry
c) Remove Entry
d) Find Entry
e) List of Entries
f) Quit
---------------------
e
1: Abob Last Abob
A Street
The City,BB 12346
Abob@gmail.com
925-555-5556

2: Larry Last Larry
Some Street
A City,QQ 25896
Larry@gmail.com
925-555-5555

3: OPaul Last OPaul
Some Street
A City,QQ 14789
OPaul@gmail.com
925-555-5555

4: Paul Last Paul
Some Street
A City,QQ 12456
Paul@gmail.com
925-555-5555

5: Ybob Last Ybob
Some Street
A City,QQ 45698
Ybob@gmail.com
925-555-5555

6: Test Test
TEst
Test,Test 12345
Test
Test

---------------------
Main Menu
a) Load From File
b) Add New Entry
c) Remove Entry
d) Find Entry
e) List of Entries
f) Quit
---------------------
d
Enter Part of all of the Last Name of the entry you wish to find:
Bob
These Entries have been found:

1:Abob Last Abob
A Street
The City,BB 12346
Abob@gmail.com
925-555-5556

2:Ybob Last Ybob
Some Street
A City,QQ 45698
Ybob@gmail.com
925-555-5555

---------------------
Main Menu
a) Load From File
b) Add New Entry
c) Remove Entry
d) Find Entry
e) List of Entries
f) Quit
---------------------
d
Enter Part of all of the Last Name of the entry you wish to find:
FDJFJKSDJKFH
No Entries Found with part of Last Name: FDJFJKSDJKFH
---------------------
Main Menu
a) Load From File
b) Add New Entry
c) Remove Entry
d) Find Entry
e) List of Entries
f) Quit
---------------------


D.1) Work Instance 1:
![image](https://github.com/NsouzaEastbay/Souza_AddressBook/assets/142674441/4fcf1c1e-88a1-4c1e-8bca-9ccd6d8bea66)
![image](https://github.com/NsouzaEastbay/Souza_AddressBook/assets/142674441/8b1834bf-42ae-4fc7-8a6f-b55325a27c43)

D.2) Work Instance 2:
![image](https://github.com/NsouzaEastbay/Souza_AddressBook/assets/142674441/1422c104-9322-4ebd-a1df-7345f697804d)
![image](https://github.com/NsouzaEastbay/Souza_AddressBook/assets/142674441/12191c12-0ecd-45f8-b37f-9dc27f932387)
![image](https://github.com/NsouzaEastbay/Souza_AddressBook/assets/142674441/8cc12802-24d8-4b9a-814e-3be4c2d61ea4)

D.3)
![image](https://github.com/NsouzaEastbay/Souza_AddressBook/assets/142674441/0cc3be48-f2fa-4b10-96f8-5fc09a7ee0dc)
![image](https://github.com/NsouzaEastbay/Souza_AddressBook/assets/142674441/f07c0786-b648-4ff4-98a3-ff3f95c8e80f)
![image](https://github.com/NsouzaEastbay/Souza_AddressBook/assets/142674441/81619c0a-aad9-4bad-bbda-258f582ee11f)

D.4)
![image](https://github.com/NsouzaEastbay/Souza_AddressBook/assets/142674441/9b5f12f7-87bb-4024-b6b1-a027c9b387c6)
![image](https://github.com/NsouzaEastbay/Souza_AddressBook/assets/142674441/0418cbc5-6173-4c9f-ba6f-17fb31c5c1db)


Section E: Commit History[ Screen shots showing the GitHub repository commit](http://borg.csueastbay.edu/~grewe/CS401/Projects/GIthubCommits.html)s,[ Show Code tree](http://borg.csueastbay.edu/~grewe/CS401/Projects/CodeTree.html)

Section F: Demonstrate Project Create YouTube video and give link in this section - The video must have clearly visible screen and text AND must include audio. You need to actively run your code and step through the steps discussed in D.1- D.4 which will show the full use of the program.