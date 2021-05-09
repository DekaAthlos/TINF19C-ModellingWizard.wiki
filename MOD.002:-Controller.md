#### Table of Contents
* [1. Scope](#Scope)
* [2. Abbreviations](#Abbreviations)
* [3. Module Requirements](#ModuleRequirements)
  * [3.1 User View](#UserView)
  * [3.2 Requirements](#Requirements)
  * [3.3 Module Context](#ModuleContext)
* [4. Analysis](#Analysis)
* [5. Design](#Design)
  * [5.1 Risks](#Risks)
* [6. Implementation](#Implementation)
* [7. Module Tests](#ModuleTests)
  * [7.1 Module Testplan](#ModuleTestplan)
  * [7.2 Module Tesreport](#ModuleTestreport)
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

# 2. Abbreviations <a name="Abbreviations"/>

# 3. Module Requirements <a name="ModuleRequirements"/>
## 3.1	User View<a name="UserView"/>
This Module should provide the user the following features (only features that have been edited or implemented):

## 3.2	Requirements<a name="Requirements"/>
The following requirements are implemented by this module: /NF100/, /F30/, /F40/, /F50/, /F80/, /BUG60/, /BUG70/, /BUG80/, /BUG110/, /BUG120/, /BUG130/, /BUG140/.

**/NF100/:** This requirement is made for future developers on this project. Since the previous project [[2](#Reference2)] was unfortunately not well maintained, variable names were not meaningful and there are a lot of dead code blocks, it is very difficult to get familiar with the project and develop the program further. This requirement deals with this problem. In the meantime many names have been replaced by meaningful names and many dead code blocks have been removed.

## 3.3	Module Context<a name="ModuleContext"/>

# 4. Analysis <a name="Analysis"/>

# 5. Design <a name="Design"/>
## 5.1 Risks <a name="Risks"/>

# 6. Implementation <a name="Implementation"/>

# 7. Module Tests <a name="ModuleTests"/>
In this section nearly all requirements will be tested separately on their functionality. Some requirements are not tested, because they have no function to test on.

Further and more detailed Tests can be found here: [[3](#Reference3)] and [[4](#Reference4)]

## 7.1 Module Testplan <a name="ModuleTestplan"/>
| Test-ID | Requirement-ID | Test Specification (Description) |
| ------------- |-------------|-------------|
| 1 | F30 | This test verifies that it is possible to add Mechanical and Hydraulic Interfaces |
| 2 | F40 | This test verifies that the CAEX output version of the exported AMLX-file is 3.0 |
| 3 | F50 | This test verifies that the mandatory attributes are highlighted and checked before exporting a file |
| 4 | F80 | This test verifies if it can pass the [AMLX Checker](https://amlcc.tarakos.de/) |
| 5 | BUG60 | This test verifies that the "Device Name" and "Vendor Name" is given before the save dialog opens |
| 6 | BUG70 | This test verifies that the current file is only cleared when the whole opening process has been finished |
| 7 | BUG80 | This test verifies that it is possible to overwrite files |
| 8 | BUG110 | This test verifies that it doesn't save an empty file after canceling the first save process |
| 9 | BUG120 | This test verifies that it doesn't clear the content of the directory on save |
| 10 | BUG130 | This test verifies if the added Role Class Libraries are all added to the AMLX file |
| 11 | BUG140 | This test verifies if custom attributes can be saved without needing a library |

## 7.2 Module Testreport <a name="ModuleTestreport"/>
| Test-ID | PASS / FAIL | When failed: Observation | Tester |
| ------------- |-------------|-------------|-------------|
| 1 | PASS | - | S. Jess |
| 2 | PASS | - | S. Jess |
| 3 | PASS | - | P. Tran |
| 4 | FAIL | [LINK TO ISSUE](https://github.com/DekaAthlos/TINF19C-ModellingWizard/issues/13) | P. Tran |
| 5 | PASS | - | P. Tran |
| 6 | PASS | - | P. Tran |
| 7 | PASS | - | P. Tran |
| 8 | PASS | - | P. Tran |
| 9 | NOT TESTED | - | S. Jess |
| 10 | FAIL | [LINK TO ISSUE](https://github.com/DekaAthlos/TINF19C-ModellingWizard/issues/46) | J. Schmidt |
| 11 | FAIL | [LINK TO ISSUE](https://github.com/DekaAthlos/TINF19C-ModellingWizard/issues/61) | J. Schmidt |

# 8. Summary <a name="Summary"/>

# 9. Appendix <a name="Appendix"/>

## 9.1 References <a name="References"/>
[1] System Requirements Specification: https://github.com/DekaAthlos/TINF19C-ModellingWizard/wiki/1.-Software-Requirements--Specification<a name="Reference1"/>  
[2] Previous Project: https://github.com/Rajkumarpulaparthi/ModellingWizard<a name="Reference2"/>  
[3] System Test Plan: https://github.com/DekaAthlos/TINF19C-ModellingWizard/wiki/4.-Systemtestplan<a name="Reference3"/>  
[4] System Test Report: https://github.com/DekaAthlos/TINF19C-ModellingWizard/wiki/5.-Systemtestreport<a name="Reference4"/>  
[5] MOD.001: GUI: https://github.com/DekaAthlos/TINF19C-ModellingWizard/wiki/MOD.001:-Graphical-User-Interface-(GUI)<a name="Reference5"/>  

## 9.2 Code <a name="Code"/>
The source code to this module can be found here: [DeviceDescription.cs](https://github.com/DekaAthlos/TINF19C-ModellingWizard/blob/master/SOURCE/DeviceDescription.cs)

Author: Phillip Tran