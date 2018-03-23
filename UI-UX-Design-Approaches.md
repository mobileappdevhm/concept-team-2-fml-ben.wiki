# UI/UX Design Approaches
## Requirement Analysis (CiE App UX)
#### We have been provided Requirements and boiled them down to the following mandatory UX features:
1. Provide overview over all classes<br>
1.1 Provide visual Identification for Departments<br>
1.2 Search function for specific classes
2. Implement a way for the User to see class descriptions
3. Map classes to locations (Buildings or Campus)
4. View contact details of lectures
5. Checkbox for selecting a class
6. Display classes the User wants to participate in a Subview or View
7. Provide an straight forward way for the User to actually sign up for a class<br>
7.1 Non Exchange Students mustn’t be able to sign up via the app
8. Provide a list of classes that are CiE in current Semester
9. Keep a list of all CiE classes the user has already taken
***
## First Concept - _"NavigationBar and TableViews"_
### **Basic Concept**
This design is centred around 4 Main-Views, navigation through each of them will be coordinated by a NavigationBar that follows the user throughout every View.<br>
Let's go over each View briefly.
### **View Concept** 
#### 1. TableView - Your Selection
- **Core Description:**<br>
**_o_** Display all selected (also pending) lectures in a ListViewdisplay, (previous Semesters and current Semester)<br>
**_o_** Click on TableCell drops down a short Description, contact data of lecturer and the Building it takes/took place in<br>
**_o_** [STRETCH] provide an option for the User to sign off a class if in current or approaching semester<br>
- **Covers UX features:**<br>
2, 4, 6, 8, 9<br>
- **Concept Art / Prototype of View**<br><br>
![Placeholder](https://uc.com.sg/wp-content/uploads/2014/08/img300x300622-330x300.png)
_Will follow shortly, work in progress_

#### 2. TableView - Catalog
- **Core Description:**<br>
**_o_** TableView presenting all classes<br>
**_o_** Click on TableCell drops down a short Description, contact data of lecturer and the Building it takes/took place in<br>
**_o_** Visual labels (displayed as coloured lines on the cell) indicate Department, Building and if CiE<br>
**_o_** SearchBar on top of view can be used to search for labels or specific string<br>
**_o_** Checkbox on every TableCell can be clicked to select intent to assign user to that class<br>
**_o_** When exiting view and having selected classes to participate in provide segue to actual sign up process<br>
- **Covers UX features:**<br>
1, 1.1, 1.2, 2, 4, 5, 7<br>
- **Concept Art / Prototype of View**<br><br>
![Placeholder](https://uc.com.sg/wp-content/uploads/2014/08/img300x300622-330x300.png)
_Will follow shortly, work in progress_

#### 3. Horizontal Split ContainerView - Locations
- **Core Description:**<br>
**_o_** [STRETCH]Upper part of View is a top down map(sketch) of campus with FH buildings<br>
**_o_** Click on TableCell drops down a short Description, contact data of lecturer and the Building it takes/took place in<br>
**_o_** Lower part of View is a Schedule of current classes (similar to ZPA schedule)<br>
**_o_** [STRETCH] Use colours as a mapping of classes to buildings ….(a dot with a color is on each building and lectures are marked with color as well)<br>
- **Covers UX features:**<br>
2, 3<br>
- **Concept Art / Prototype of View**<br><br>
![Placeholder](https://uc.com.sg/wp-content/uploads/2014/08/img300x300622-330x300.png)
_Will follow shortly, work in progress_

#### 4. StackView - Profile 
- **Core Description**: <br>_(probably each of these should trigger segue to detailed view)_<br>
**_o_** Profile Information for example: ECT’s score, CiE score …<br>
**_o_** Selectable Options for user for example: Display already taken classes?, only display CiE classes?…<br>
**_o_** Present current profile and app information for example: Version, Logout button…<br>
- **Covers UX features:**<br>
9, 7.1<br>
- **Concept Art / Prototype of View**<br><br>
![Placeholder](https://uc.com.sg/wp-content/uploads/2014/08/img300x300622-330x300.png)
_Will follow shortly, work in progress_

***
## Your Concept ? 