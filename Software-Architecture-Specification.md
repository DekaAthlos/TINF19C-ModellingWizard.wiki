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
* [4 Subsystem specification](#SS)
  * [4.1 MOD.001: Graphical User Interface (GUI)](#SS1)
    * [4.1 MOD.001: GUI customization](#SSU1)
    * [4.1 MOD.001: GUI simplification](#SSU2)
    * [4.1 MOD.001: GUI extension & repair](#SSU3)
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

Almost all the logic is contained in the controller, which thus forms the center of the entire system architecture and contains the functionalities. There is basically only one layer that is accessible to the user, the GUI.

The controller is the main control unit. It is responsible for the communication with the GUI and the external systems added for conversions. This interface is the core of the whole plugin and is responsible for functionalities, but also the integration of additional functions like saving or loading AMLX packages. In the Modelling Wizard project, no additional mod-el was used, but the controller also takes over the functions. More details in the explana-tion of the Model-View-Control (MVC) architecture principle.

![Screenshot 2020-11-10 100640](https://user-images.githubusercontent.com/72601083/98653045-cc728800-233c-11eb-94a1-b395c25000c3.png)
_Figure 2 - System Design_

The plugin was designed and developed in a Model-View-Control (MVC) architecture, which resembles a cycle. The user can use the plugin by accessing the GUI. However, the actions he performs in the GUI are not processed in the GUI but in the controller. The con-troller executes the changes, also called manipulations, in the background. The changes are then updated on the GUI, so that the user thinks that the changes were made directly in the GUI (compare figure 1).


![grafik](https://user-images.githubusercontent.com/72601083/98341992-075c7f00-2010-11eb-8ca8-804dd3b36d0b.png)

_Figure 1 – MVC Architecture [1]_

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


# 4. Subsystem specification <a name="SS"/>

## 4.1 MOD.001: Graphical User Interface (GUI) <a name="SS1"/>

This module and its submodules have the task to improve the GUI to achieve a good usabil-ity. Furthermore, the module deals with bug fixing, because bugs are caused by errors in the GUI and therefore must be prevented there as well.

![grafik](https://user-images.githubusercontent.com/72601083/98653295-28d5a780-233d-11eb-87c3-b91883a46544.png)

### 4.1.1 SUBMOD.001: GUI customization <a name="SSU1"/>

![grafik](https://user-images.githubusercontent.com/72601083/98653938-efea0280-233d-11eb-9519-91e597d6dab6.png)

### 4.1.2 SUBMOD.002: GUI simplification <a name="SSU2"/>

![grafik](https://user-images.githubusercontent.com/72601083/98653978-0001e200-233e-11eb-83a6-39135a34f1de.png)

### 4.1.3 SUBMOD.003: GUI extension & repair <a name="SSU3"/>

![grafik](https://user-images.githubusercontent.com/72601083/98654030-114aee80-233e-11eb-977a-f9516e0540cb.png)

## 4.2 MOD.002: Controller functionalities <a name="SS2"/>

This module is about the functional extensions for file formats, for the CAEX formats files of version 2.15 and 3.0 should be possible.

![grafik](https://user-images.githubusercontent.com/72601083/98653205-08a5e880-233d-11eb-9efd-9b67eff0408d.png)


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
