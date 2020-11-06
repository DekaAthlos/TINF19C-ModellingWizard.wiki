## **Contents**


**[1.] Introduction**

[1.1.Glossar]

**[2.] System Overview**

[2.1.System Environment]

[2.2.Software Environment]

[2.3.Quality Goals]

[2.3.1.Usability]

[2.3.2.Bug fixing]

**[3.] Architectural Concept**

[3.1.Architectural Model]

[3.2.Usability concept]

**[4.] System design**

**[5.] Subsystem specification**

[5.1. MOD.001: Graphical User Interface (GUI)]

[5.2. MOD.002: Controller functionalities]

**[6.] Technical Concepts**

[6.1.Persistence]

[6.2.User Interface]

[6.3.Ergonomics]

[6.4.Communication with other IT-Systems]

[6.5.Deployment]

[6.6.Data Validation]

[6.7.Exception Handling]

[6.8.Internationalization]

[6.9.Testability]

[6.10.Availability]

**[7.] Figures**

**[8.] References**

 
# 1. Introduction

The goal of this project is to further develop and improve a plugin for the AutomationML editor. Main part is the improvement of the graphical user interface. To achieve this, the usability is one of the main components. Furthermore, the existing bugs should be handled.
 The goal is to be able to create, save and edit files in the CAX 2.15 and 3.0 standard.

## 1.1 Glossar

**.NET** The .NET Framework is a software development and runtime environment developed by Microsoft for Microsoft Windows.

**C#** High level language often used for programming

**GUI** Graphical User Interface

**AML** Automation mark-up language is an open standard data format for storing and exchanging plant planning data.

**AMLX** AML Package to store also not AML files in one package

**CAX** Standard of AML files


# 2. System Overview
  
## 2.1 System Environment

The way to access and work with the plugin is via the AutomationML editor. There you can install the plugin and use the graphical interface. In the plugin you can create and edit AMLX packagesto use them in the AutomationML editor.

Among others the IODD and GSD converter are used as neighboring systems.
  
## 2.2 Software Environment

That the plugin works you need at least version 4.5 of the .Net framework, because it was developed in C# using the .net framework. This version of the framework is available from Windows Vista or later. Furthermore, the plugin is only available in the AutomationML editor and is not a standalone software.

## 2.3 Quality Goals

In order to achieve the quality goals, different criteria are considered. These include:
    
### 2.3.1 Usability

Usability is the key aspect in the whole project. For this purpose, a GUI was created to enable the user to use it as easy as possible. Intuitive control is very important, but also an attractive design is necessary to create the highest possible user experience.High user experience is essential for a plugin to be successful in simplifying work steps. **(further information in the usability concept)**

### 2.3.2 Bug fixing

Functions that are already implemented should be fixed, that the plugin works without any errors or bugs, which are not intended.Another milestone to keep the quality high is the fixing of bugs that cause unwanted behavior or even fatal errors.


# 3. Architectural Concept

The Plugin is based on the work of a student team and a master student of the company Balluff, which already programmed the basic functionalities. Main part of the architecture is the GUI and the controller. The GUI displays all functionalities and the controller contains the logic.

## 3.1 Architectural Model

Almost all the logic is contained in the controller, which thus forms the center of the entire system architecture and contains the functionalities. There is basically only one layer that is accessible to the user, the GUI.

![grafik](https://user-images.githubusercontent.com/72601083/98341898-e300a280-200f-11eb-88fb-8bb6889e4a14.png)
_Figure 1 - Architecture Model_

As shown in figure 1, the controller is the main control unit. It is responsible for the communication with the GUI and the external systems added for conversions. This interface is the core of the whole plugin and is responsible for functionalities, but also the integration of additional functions like saving or loading AMLX packages. More details in the explanation of the Model-View-Control (MVC) architecture principle.

The plugin was designed and developed in a Model-View-Control (MVC) architecture, which resembles a cycle.The user can use the plugin by accessing the GUI. However, the actions he performs in the GUI are not processed in the GUI but in the controller. The controller executes the changes, also called manipulations, in the background. The changes are then updated on the GUI, so that the user thinks that the changes were made directly in the GUI (compare figure 2).

![grafik](https://user-images.githubusercontent.com/72601083/98341992-075c7f00-2010-11eb-8ca8-804dd3b36d0b.png)
Figure 2 – MVC Architecture [1]

## 3.2 Usability concept

The criteria for good usability are:

- **Color scheme** :

A good coloration can be created by an attractive choice of colors and their coordinated contrasts.

- **Design:**

When designing the plugin, an appealing arrangement is important. It should be clearly recognizable which function is behind which visual elements and how the user can navigate through the plugin.

- **Intuitiveness:**

Intuitiveness is a key component of good usability which means that the user understands the plugin without a long training period.

- **Recognition value:**

This means that similar functions should be realized with the same sequences. This makes it easier for the user to find his way around the functions and increases user friendliness.

Based on the criteria just defined, the graphical interface is adapted and optimized. Functionality is very important but should not negatively influence the usability. Nevertheless, compromises must be made in terms of feasibility.

# 4. System design

![grafik](https://user-images.githubusercontent.com/72601083/98342081-31ae3c80-2010-11eb-85fa-bf48e3fa7872.png)
_Figure 3 - System Design_

The system design specifies the architecture model. In special the AMLX package, IODD and GSD conversion interfaces. The system design also describes the types which can be loaded and saved as AMLX package.

# 5. Subsystem specification

## 5.1 MOD.001: Graphical User Interface (GUI)

This module has the task to improve the GUI to achieve a good usability. Furthermore, the module deals with bug fixing, because bugs are caused by errors in the GUI and therefore must be prevented there as well.

| **MOD.001** | Graphical User Interface |
| --- | --- |
| **System requirements covered:** | /NF10/, /NF20/, /NF30/, /NF40/, /NF50/, /NF60/, /NF70/, /NF80/, /NF90/, /F20/, /F50/, /F60/, /F70/, /BUG10/, /BUG20/, /BUG30/ |
| **Service:** | - Improve and customize the GUI
 - Remove bugs and handle errors
 - Add functionalities to the GUI
 - Delete unused and useless & confusing functionalities |

| **Interfaces:** |
- Controller – GUI interface
- User actions (the possible actions from users that can cause errors)|

| **External Data:** |
- No external data required |

| **Storage location:** |
|

## 5.2 MOD.002: Controller functionalities

This module is about the functional extensions for file formats, for the CAEX formats files of version 2.15 and 3.0 should be possible.

| **MOD.002** | Controller functionalities |
| --- | --- |
| **System requirements covered:** | /F40/ |

|  **Service:** |
- Handle input and output file format
- Allow CAEX 2.1 & CAEX 3.0 as file format
- Handle file validation|

| **Interfaces:** |
- User input (the input file)
- Controller interface to save and open files |

| **External Data:** |
- CAEX format rules|

| **Storage location:** ||


# 6. Technical Concepts

## 6.1 Persistence

Persistence is given by the package format. AMLX packages can be created and edited by the plugin. This format is also used in AutomationML and therefore it is possible to open the AMLX packages and use them in the editor.

## 6.2 User Interface

The graphical user interface (GUI) is the interface between user and program logic. The GUI allows the user to add new devices to the AutomationML Editor using the Modelling Wizard plugin.

## 6.3 Ergonomics

It is important for an ergonomic GUI to be intuitive. There are simple rules to follow to make the user experience as good and appealing as possible. This includes making sure that the design is appealing and that it is created in such a way that the user intuitively understands how to use it.

## 6.4 Communication with other IT-Systems

In the plugin there are use cases, for which external converter systems are integrated. These include the IODD converter and the GSD converter for AutomationML. With the converters IODD and GSD files can be converted into AML files to realize the functions of the plugin.

## 6.5 Deployment

It is not a stand-alone software that can be used without AutomationML. The plugin must be installed in the AutomationML editor using the plugin manager of AutomationML to install the .dll file.

## 6.6 Data Validation

The data check takes place in the background by the controller. This includes incorrect entries and missing information, which must be specified as mandatory information.

## 6.7 Exception Handling

The exception handling must be done to prevent errors caused by the user while using the GUI. Therefore &quot;try-catch&quot; blocks are used to prevent unwanted behavior of the program.

## 6.8 Internationalization

Since the language for the plugin and the user manual is English, the tool can be used internationally. But it is not possible to change the language individually, therefore English is obligatory.

## 6.9 Testability

To get an overview of the tests, the system test plan provides further information and the system test report contains their results.

## 6.10 Availability

The program is only distributed on GitHub and GitHub is the only possible source.


# 7. Figures

[Figure 1 - Architecture Model 5](#_Toc55376101)

[Figure 2 – MVC Architecture [1] 6](/I:%5CDokumente%5CDH-BW%5C3.Semester%5CSoftware%20Engineering%5CTINF19C_SAS_Team_2_v0.2.docx#_Toc55376102)

[Figure 3 - Component Diagram 6](#_Toc55376103)

[Figure 4 - System Design 8](#_Toc55376104)


# 8. References

| [1] | „Wikipedia,&quot; 4 November 2020. [Online]. Available: https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller. |
| --- | --- |