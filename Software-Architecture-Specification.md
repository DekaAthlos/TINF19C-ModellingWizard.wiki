#### Table of Contents
* [1. Introduction](#I)
  * [1.1 Glossar](#G)
* [2. System Overview](#S)
  * [2.1 System Environment](#S1)
  * [2.2 Software Environment](#S2)
  * [2.3 Quality Goals](#S3)
  * [2.3.1 Usability](#S4)
  * [2.3.2 Bug fixing](#S5)
* [3. Architectural Concept](#AC)
  * [3.1 Architectural Model](#AC1)
  * [3.2 Usability concept](#AC2)
  * [3.3 Code Quality](#AC3)
* [4 Subsystem specification](#SS)
  * [4.1 MOD.001: Graphical User Interface (GUI)](#SS1)
  * [4.2 MOD.002: Controller functionalities](#SS2)
* [5. Technical Concepts](#TC)
  * [5.1 Persistence](#TC1)
  * [5.2 User Interface](#TC2)
  * [5.3 Ergonomics](#TC3)
  * [5.4 Communication with other IT-Systems](#TC4)
  * [5.5 Deployment](#TC5)
  * [5.6 Data Validation](#TC6)
  * [5.7 Exception Handling](#TC7)
  * [5.8 Internationalization](#TC8)
  * [5.9 Testability](#TC9)
  * [5.10 Availability](#TC10)
* [6. References](#R)

# Changelog

| Version | Date | Author | Comment |
| ------------- |-------------|-------------|-------------|
| V0.1 | 26.10.2020 | Simon Jess | created |
| V1.0 | 10.11.2020 | Simon Jess | last released version |
| V1.1 | 15.03.2021 | Simon Jess | Remake of subsystem Specifications |
| V1.2 | 18.04.2021 | Simon Jess | Specify modules |


***

# 1. Introduction <a name="I"/>

The goal of this project is to further develop and improve a plugin for the AutomationML editor. Main part is the improvement of the graphical user interface. To achieve this, the usability is one of the main components. Furthermore, the existing bugs should be handled.
 The goal is to be able to create and save files of the CAX 2.15 or 3.0 standard.

## 1.1 Glossar <a name="G"/>

**.NET** The .NET Framework is a software development and runtime environment developed by Microsoft for Microsoft Windows.

**C#** High level language often used for programming

**GUI** Graphical User Interface

**AML** Automation mark-up language is an open standard data format for storing and exchanging plant planning data.

**AMLX** AML Package to store also not AML files in one package

**CAX** File format of AML Device files


# 2. System Overview <a name="S"/>
  
## 2.1 System Environment <a name="S1"/>

The way to access and work with the plugin is via the AutomationML editor. There you can install the plugin and use the graphical interface. In the plugin you can create and edit AMLX packagesto use them in the AutomationML editor.

Among others the IODD and GSD converter are used as neighboring systems.
  
## 2.2 Software Environment <a name="S2"/>

That the plugin works you need at least version 4.5 of the .Net framework, because it was developed in C# using the .net framework. This version of the framework is available from Windows Vista or later. Furthermore, the plugin is only available in the AutomationML editor and is not a standalone software.

## 2.3 Quality Goals <a name="S3"/>

In order to achieve the quality goals, different criteria are considered. These include:
    
### 2.3.1 Usability <a name="S4"/>

Usability is the key aspect in the whole project. For this purpose, a GUI was created to enable the user to use it as easy as possible. Intuitive control is very important, but also an attractive design is necessary to create the highest possible user experience.High user experience is essential for a plugin to be successful in simplifying work steps. **(further information in the usability concept)**

### 2.3.2 Bug fixing <a name="S5"/>

Functions that are already implemented should be fixed, that the plugin works without any errors or bugs, which are not intended.Another milestone to keep the quality high is the fixing of bugs that cause unwanted behavior or even fatal errors.


# 3. Architectural Concept <a name="AC"/>

## 3.1 Architectural Model <a name="AC1"/>

The plugin was designed and developed in a Model-View-Control (MVC) architecture, which resembles a cycle. The user can use the plugin by accessing the GUI. However, the actions he performs in the GUI are not processed in the GUI but in the controller. The con-troller executes the changes, also called manipulations, in the background. The changes are then updated on the GUI, so that the user thinks that the changes were made directly in the GUI (compare figure 1).


![grafik](https://user-images.githubusercontent.com/72601083/98341992-075c7f00-2010-11eb-8ca8-804dd3b36d0b.png)

_Figure 1 – MVC Architecture [1]_


Almost all the logic is contained in the controller, which thus forms the center of the entire system architecture and contains the functionalities. There is basically only one layer that is accessible to the user, the GUI.

The controller is the main control unit. It is responsible for the communication with the GUI and the external systems added for conversions. This interface is the core of the whole plugin and is responsible for functionalities, but also the integration of additional functions like saving or loading AMLX packages. In the Modelling Wizard project, no additional mod-el was used, but the controller also takes over the functions. More details in the explana-tion of the Model-View-Control (MVC) architecture principle.

![Screenshot 2020-11-10 100640](https://user-images.githubusercontent.com/72601083/98653045-cc728800-233c-11eb-94a1-b395c25000c3.png)
_Figure 2 - System Design_


## 3.2 Usability concept <a name="AC2"/>

**The criteria for good usability are:**

**Color scheme**:
A good coloration can be created by an attractive choice of colors and their coordinated contrasts.

**Design:**
When designing the plugin, an appealing arrangement is important. It should be clearly recognizable which function is behind which visual elements and how the user can navigate through the plugin.

**Intuitiveness:**
Intuitiveness is a key component of good usability which means that the user understands the plugin without a long training period.

**Recognition value:**
This means that similar functions should be realized with the same sequences. This makes it easier for the user to find his way around the functions and increases user friendliness.

**Implementation guideline:**

After carrying out the usability test, guidelines were developed, based on which the GUI improvements are to be made. Therefore, the GUI must meet the following guidelines:

*  The same colors that are used in the AML editor should be used to create a consistent color scheme.

*  Contrasts and frames should be used to emphasize input or fields of interaction  and empty areas should be avoided to create an attractive and tidy design. The layout of the GUI should also match the style of the AML editor.

*  The design and layout should be self-explanatory and reinforce the previous point in order to allow an intuitive use.

* The controls should be as close as possible to those of the AML editor, so that the user of the AML editor can find his way around faster.

**Based on the criteria just defined and the developed guidelines the graphical interface is adapted and optimized.  Functionality is very important but should not negatively influence the usability. Nevertheless, compromises must be made in terms of viability.**

## 3.3 Code Quality <a name="AC3"/>

Due to the fact that an already existing software has to be further developed, the code quality is definitely a problem. The previous project was programmed by a mechanical engineer, who taught himself how to program based on the implementation. Due to this prerequisite, the code quality is often poor and hardly or not at all documented. 
As a result, it was determined that one of our quality goals, in order to meet the requirements of a well-functioning and documented software, is to improve the code quality and code basis through criteria such as a Clean Code by Robert Cecil Martin.


# 4. Subsystem specification <a name="SS"/>

## 4.1 MOD.001: Graphical User Interface (GUI) <a name="SS1"/>

This module and its submodules have the task to improve the GUI to achieve a good usabil-ity. Furthermore, the module deals with bug fixing, because bugs are caused by errors in the GUI and therefore must be prevented there as well.

| <MOD.001>     | Graphical User Interface |
| ------------- |-------------|
| **System requirements covered:** | /NF10/, /NF20/, /NF30/, /NF40/, /NF50/, /NF60/, /NF70/, /NF80/, /NF90/, /NF100/, /F10/, /F20/, /F60/, /F70/, /F80/, /BUG10/, /BUG20/, /BUG30/ |
| **Services:** |The graphical user interface, is designed to recognize input from the user and send it to the controller by calling event functions:|
| **Interfaces:** |-No interface used|
| **External Data:** |-No external data required|
| **Storage location:** |[SOURCE/DeviceDescription.Designer.cs](https://github.com/DekaAthlos/TINF19C-ModellingWizard/blob/fe511fcf108d6d63a6c35f3842293101b6d263dc/SOURCE/DeviceDescription.Designer.cs)|


## 4.2 MOD.002: Controller<a name="SS2"/>

This module is about the functional extensions for file formats, for the CAEX formats files of version 2.15 and 3.0 should be possible.

| <MOD.002>     | Controller |
| ------------- |-------------|
| **System requirements covered:** | /F40/, /F50/ |
| **Services:** |The controller is the logic distribution. It triggers the actions as soon as the GUI calls an event: <br>- Allow CAEX 3.0 as file format|
| **Interfaces:** ||
| **External Data:** ||
| **Storage location:** |[SOURCE/DeviceDescription.cs](https://github.com/DekaAthlos/TINF19C-ModellingWizard/blob/fe511fcf108d6d63a6c35f3842293101b6d263dc/SOURCE/DeviceDescription.cs)|



# 5. Technical Concepts <a name="TC"/>

## 5.1 Persistence <a name="TC1"/>

Persistence is given by the package format. AMLX packages can be created and edited by the plugin. This format is also used in AutomationML and therefore it is possible to open the AMLX packages and use them in the editor.

## 5.2 User Interface <a name="TC2"/>

The graphical user interface (GUI) is the interface between user and program logic. The GUI allows the user to add new devices to the AutomationML Editor using the Modelling Wizard plugin.

## 5.3 Ergonomics <a name="TC3"/>

It is important for an ergonomic GUI to be intuitive. There are simple rules to follow to make the user experience as good and appealing as possible. This includes making sure that the design is appealing and that it is created in such a way that the user intuitively understands how to use it.

## 5.4 Communication with other IT-Systems <a name="TC4"/>

In the plugin there are use cases, for which external converter systems are integrated. These include the IODD converter and the GSD converter for AutomationML. With the converters IODD and GSD files can be converted into AML files to realize the functions of the plugin.

## 5.5 Deployment <a name="TC5"/>

It is not a stand-alone software that can be used without AutomationML. The plugin must be installed in the AutomationML editor using the plugin manager of AutomationML to install the .dll file.

## 5.6 Data Validation <a name="TC6"/>

The data check takes place in the background by the controller. This includes incorrect entries and missing information, which must be specified as mandatory information.

## 5.7 Exception Handling <a name="TC7"/>

The exception handling must be done to prevent errors caused by the user while using the GUI. Therefore &quot;try-catch&quot; blocks are used to prevent unwanted behavior of the program.

## 5.8 Internationalization <a name="TC8"/>

Since the language for the plugin and the user manual is English, the tool can be used internationally. But it is not possible to change the language individually, therefore English is obligatory.

## 5.9 Testability <a name="TC9"/>

To get an overview of the tests, the system test plan provides further information and the system test report contains their results. Overall, created AML file should be validated by the AML Component Checker.

## 5.10 Availability <a name="TC10"/>

The program is only distributed on GitHub and GitHub is the only possible source.


# 6. References <a name="R"/>

| [1] | „Wikipedia,&quot; 4 November 2020. [Online]. Available: https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller. |
| --- | --- |
| [2] | SAS INF17C, Jahr 2019 |
