Section A: Description
A.1) State of the System: The system works to the specifications that are given. A user can choose from a list on the main menu the action they which to take which includes adding entries from an outside file, adding a new entry, removing an entry, find a specific entry, and listing all entries. There is also the option to end the program from that menu. The saving of all the entries does not persist between runs of the program but while the program is running all entered entries, whether from an outside file or from the user directly are stored in a list that is sorted by the contact's last name. 
 
A.2) List of Classes:

AddressBookApplication(): The class that holds the main function which calls the menu on the running of the program.

AddressBook(): The class responsible for storing any entry to an array list that will store everything input as well as import data from a file, remove entries, and find entries. Most of these functions are quick as only the list function does anything other than append to a list as the list function is what is responsible for sorting a list that will be displayed to the user. This allows for O(1) insertion and O(N) removal time because insertion adds to the end of an array and removal works by removing that specific entry's index which means other entries must be moved. There is also an array that is stored which is responsible for saving the index numbers of any entries that are found using find so that removal is simple as to just need to remove that entry's index number from the list. 

Menu(): The class called by AddressBookApplication that prompts the user for what action they which to take. The class takes in a user input and uses that to call the appropriate function as well as collect the data that needs to be passed to that function such as the information to create an address entry if b is selected, the name of the file that will be imported if a is selected, and the part of the last name that will be searched to either find the entry or find entries for removal.

AddressEntry(): Class responsible for constructing the entry before it is added to the list as well as writing that data to a string. This class also has all of the getters and setters that are used by the program. 


Section B: JavaDoc URL: https://nsouzaeastbay.github.io/Souza_AddressBook/

Section C: UML/Design contains the following.
C.1) UML Class Hierarchy Diagram: showing Hierarchy and Cardinality and Object Associations for this project.

Section D: Working Screenshots:
[ProgramOutput.pdf](https://github.com/NsouzaEastbay/Souza_AddressBook/files/14407185/ProgramOutput.pdf)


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


Section E: Commit History
![image](https://github.com/NsouzaEastbay/Souza_AddressBook/assets/142674441/a1ce64ea-a73e-43bf-b4dc-cfd901821dac)
![image](https://github.com/NsouzaEastbay/Souza_AddressBook/assets/142674441/67d42558-735d-4d68-98c5-06b9a8420bb5)
![image](https://github.com/NsouzaEastbay/Souza_AddressBook/assets/142674441/9569e021-0811-4c60-be97-8d6183387329)



Section F: Demonstrate Project Create YouTube video and give link in this section - The video must have clearly visible screen and text AND must include audio. You need to actively run your code and step through the steps discussed in D.1- D.4 which will show the full use of the program.