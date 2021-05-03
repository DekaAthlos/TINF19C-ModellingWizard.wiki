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
* [7. Module Test](#ModuleTest)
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
This module documentation explains the GUI in more detail. It shows how the plugin is graphically structured and which features are implemented. The individual functions are tested in advance (see SRS) and their results are documented here. If there are existing problems, they are also listed here and possible solutions are explained in more detail.

It can also serve as a programming guide, if further features should be implemented.

# 2. Definitions <a name="Definitions"/>
* **GUI** - Graphical User Interface  
* **SRS** - System Requirement Specification  

# 3. Module Requirements <a name="ModuleRequirements"/>
## 3.1	User View<a name="UserView"/>
This Module should provide the user the following features (only features that have been edited or implemented):

1. A separate window for the plugin
2. A better graphical experience to the [previous project](https://github.com/Rajkumarpulaparthi/ModellingWizard)
    - Using the entire space of the window
    - Non-resizable rows (cause it is redundant)
    - In general the design of all elements e.g. colors, shape, size...
3. Link to the Manual
4. Load Attributes of the Generic Data on startup
5. Load new Standard-Libraries e.g. Electrical Connector Library
6. Optional: Auto-Update vendor and device name in Generic Data

## 3.2	Requirements<a name="Requirements"/>
The following requirements are implemented by this module: /NF10/, /NF20/, /NF30/, /NF40/, /NF50/, /NF60/, /NF70/, /NF80/, /NF90/, /F10/, /F20/, /F60/, /F70/, /BUG10/, /BUG20/, /BUG30/

**/NF10/:**

## 3.3	Module Context<a name="ModuleContext"/>

# 4. Analysis <a name="Analysis"/>

# 5. Design <a name="Design"/>
## 5.1 Risks <a name="Risks"/>

# 6. Implementation <a name="Implementation"/>

# 7. Module Test <a name="ModuleTest"/>

# 8. Summary <a name="Summary"/>

# 9. Appendix <a name="Appendix"/>

## 9.1 References <a name="References"/>
 * [1. SRS](https://github.com/DekaAthlos/TINF19C-ModellingWizard/wiki/1.-Software-Requirements--Specification)

## 9.2 Code <a name="Code"/>
The source code to this module can be found: [DeviceDescription.Designer.cs](https://github.com/DekaAthlos/TINF19C-ModellingWizard/blob/master/SOURCE/DeviceDescription.Designer.cs)