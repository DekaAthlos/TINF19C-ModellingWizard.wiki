#### Table of Contents
* [1. Scope](#Scope)
* [2. Definitions](#Definitions)
* [3. Module Requirements](#ModuleRequirements)
  * [3.1 User View](#UserView)
  * [3.2 Requirements](#Requirements)
  * [3.3 Module Context](#ModuleContext)
* [4. Analysis](#Analysis)
* [5. Design](#Design)
  * [5.1 Risks](#Risks)
* [6. Implementation](#Implementation)
* [7. Module Tests](#ModuleTests)
* [8. Summary](#Summary)
* [9. Appendix](#Appendix)
  * [9.1 References](#References)
  * [9.2 Code](#Code)

# Changelog

| Version | Date | Author | Comment |
| ------------- |-------------|-------------|-------------|
| V0.1 | 21.10.2020 | Phillip Tran | created|
| V1.0 | 03.05.2021 | Phillip Tran | Fill document|

***

# 1. Scope <a name="Scope"/>
This module documentation explains the GUI in more detail. It shows how the plugin is graphically structured and which features are implemented. The individual functions are tested in advance [[1](#Reference1)] and their results are documented here. If there are existing problems, they are also listed here and possible solutions are explained in more detail.

It can also serve as a programming guide, if further features should be implemented.

# 2. Definitions <a name="Definitions"/>
* **GUI** - Graphical User Interface
* **SRS** - System Requirement Specification
* **STP** - System Test Plan
* **STR** - System Test Report
* **AMLX** - AML Package
* **CAEX** - Computer Aided Engineering Exchange

# 3. Module Requirements <a name="ModuleRequirements"/>
## 3.1	User View<a name="UserView"/>
This Module should provide the user the following features (only features that have been edited or implemented):

1. A separate window for the plugin
2. A better graphical experience to the previous project [[2](#Reference2)]
    - Using the entire space of the window
    - Non-resizable rows (cause it is redundant)
    - In general the design of all elements e.g. colors, shape, size...
3. Link to the Manual
4. Load Attributes of the Generic Data on startup
5. Load new Standard-Libraries e.g. Electrical Connector Library

Optional:
1. Auto-Update vendor and device name in Generic Data
2. Additional visual changes

## 3.2	Requirements<a name="Requirements"/>
The following requirements are implemented by this module: /NF10/, /NF20/, /NF30/, /NF40/, /NF50/, /NF60/, /NF70/, /NF80/, /NF90/, /NF100/ /F10/, /F20/, /F60/, /F70/, /BUG10/, /BUG20/, /BUG30/, /BUG40/, /BUG50/, /BUG90/, /BUG100/.

**/NF10/, /NF30/, /NF40/, /NF50/, /NF60/, /NF70/, /NF80/, /NF90/, /F10/:** These requirements are primarily just visual changes that should improve the usability of the GUI and give the user a better experience with the plugin. The main focus here is to make sure that all the space is used, the colors are rearranged and that the buttons can be used more intuitively. All the graphical changes have been implemented in the meantime. Other improvements have also been incorporated into the program to further increase usability.

**/NF20/, /BUG40/:** This requirement is about loading the Generic Data of a new or opened file on startup. This is important to make it clearer to the user that certain parameters in the Generic Data attributes are mandatory (marked in red). If these attributes are not filled in, an error message appears, but the user does not know which attributes are missing in which class. This is fixed by this requirement. This function has been fulfilled. It displays attributes of the Generic Data to the user when a new file or an open file is selected. There was a bug which was fixed by the requirement /NF20/. If the attributes of the Generic Data class were not loaded, an empty file was exported when saving.


**/NF100/:** This requirement is made for future developers on this project. Since the previous project [[2](#Reference2)] was unfortunately not well maintained, variable names were not meaningful and there are a lot of dead code blocks, it is very difficult to get familiar with the project and develop the program further. This requirement deals with this problem. In the meantime many names have been replaced by meaningful names and many dead code blocks have been removed.

**/F20/:** The last column of each table has a Checkbox called "Add to AML-File". This should be removed and every Class / Interface added should be automatically added to the File, without checking the Checkbox. This requirement has been realized. There is no need to check the "Add to AML-File"-Checkbox anymore.

**/F60/, /F70/:** This requirement is about deleting rows of the tables for classes. The deletion has already been implemented, but it did not work properly. Only the content was deleted from the rows, the row itself was accordingly empty, but still existed. The deletion is now fully functional, and it can no longer happen that empty rows exist, since the user can only create new rows by dragging in classes.


**/BUG10/, /BUG20/, /BUG30/:** This bug has a high priority because it restricts the use of the plugin. There is an error message caught by the program. If you enter a new role name under Generic Data / Interfaces / Documents, then click on another field and then click again on one of the fields marked blue in Figure 1, you get an error. There is also an error that occurs when clicking on the triangle. So this is not an error message that was intended by the developer(s). This issue has been fixed by catching this error and handle the exception.

![](https://user-images.githubusercontent.com/72601495/97195960-30794600-17ac-11eb-8a84-4cf5beabee08.png)  
_Figure 1 /BUG10/, /BUG20/ & /BUG30/_

**/BUG50/:** This bug is triggered when opening a new file. The "Vendor Name" label as shown in Figure 2 is changed to the path of the opened file, which should not happen. This bug has been fixed in the meantime.

![](https://user-images.githubusercontent.com/66569962/117162278-ec05dd00-adc2-11eb-8ac9-f6e7627d8b1b.png)  
_Figure 2 /BUG50/_

**/BUG90/:** It turns out that there is a bug when saving the file. The explorer does not open consistently. So there were cases where the explorer did not open. This bug has been fixed. There are now two options for saving the file. "Save" opens an explorer where the location can be chosen. Save & Close" also opens an explorer, but when saving, the plugin's data is reset. This allows the user to create more files now.

**/BUG100/:** There is another bug when you click on "Load Library". An explorer is opened, and all standard libraries are cleared on the right side of the display. But this should not happen if the user closes the explorer without having selected new libraries, so when he cancels the process. This bug has also been fixed.

## 3.3	Module Context<a name="ModuleContext"/>
This module provides a graphical interface to 

# 4. Analysis <a name="Analysis"/>

# 5. Design <a name="Design"/>
## 5.1 Risks <a name="Risks"/>

# 6. Implementation <a name="Implementation"/>

# 7. Module Tests <a name="ModuleTests"/>

For further and more detailed Tests can be found here: [[3](#Reference3)] and [[4](#Reference4)]

# 8. Summary <a name="Summary"/>

# 9. Appendix <a name="Appendix"/>

## 9.1 References <a name="References"/>
[1] System Requirements Specification: https://github.com/DekaAthlos/TINF19C-ModellingWizard/wiki/1.-Software-Requirements--Specification<a name="Reference1"/>  
[2] Previous Project: https://github.com/Rajkumarpulaparthi/ModellingWizard<a name="Reference2"/>  
[3] System Test Plan: https://github.com/DekaAthlos/TINF19C-ModellingWizard/wiki/4.-Systemtestplan<a name="Reference3"/>  
[4] System Test Report: https://github.com/DekaAthlos/TINF19C-ModellingWizard/wiki/5.-Systemtestreport<a name="Reference4"/>  
## 9.2 Code <a name="Code"/>
The source code to this module can be found here: [DeviceDescription.Designer.cs](https://github.com/DekaAthlos/TINF19C-ModellingWizard/blob/master/SOURCE/DeviceDescription.Designer.cs)

Author: Phillip Tran