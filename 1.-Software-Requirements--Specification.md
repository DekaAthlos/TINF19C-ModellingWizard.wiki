#### Table of Contents
* [1. Goal](#Goal)
* [2. Use Cases](#UC)
  * [2.1 <UC.001> “Create device manually”](#UC1)
  * [2.2 <UC.002> “Create interface or load interface from Library”](#UC3)
  * [2.3 <UC.003> “View device data and device interface data”](#UC4)
  * [2.4 <UC.004> “Reloading and editing an AML device description”](#UC5)
  * [2.5 <UC.005> “Add Attachments for the Device”](#UC6)
  * [2.6 <UC.006> “Format output as CAEX version 3.0”](#UC7)
* [3. Non-functional Requirements](#NF)
  * [3.1 /NF10/Overview](#NF1)
  * [3.2 /NF20/Load Attributes](#NF2)
  * [3.3 /NF30/Application Load Toolbar](#NF3)
  * [3.4 /NF40/Application Load Window Sizing](#NF4)
  * [3.5 /NF50/Rename Documents](#NF5)
  * [3.6 /NF60/Resizable Rows](#NF6)
  * [3.7 /NF70/Header Overview](#NF7)
  * [3.8 /NF80/Design of the Button’s](#NF8)
  * [3.9 /NF90/Design of the Tab’s](#NF9)
  * [3.10 /NF100/Code Quality](#NF10)
* [4. Functional Requirements](#F)
  * [4.1 /F10/Link to Manual](#F1)
  * [4.2 /F20/Add Button at Interfaces](#F2)
  * [4.3 /F30/Mechanical and Hydraulic Interfaces](#F3)
  * [4.4 /F40/CAEX 3.0 Output](#F5)
  * [4.5 /F50/Parameter Requirements](#F6)
  * [4.6 /F60/Delete Empty Fields](#F7)
  * [4.7 /F70/Delete Button](#F8)
  * [4.8 /F80/Testability of AML device](#F9)
* [5. Bug Fixes](#B)
  * [5.1 /BUG10/Generic Information Exception](#B1)
  * [5.2 /BUG20/Electrical Interfaces Exception](#B2)
  * [5.3 /BUG30/Generic Information Table Exception](#B3)
* [6. References](#Ref)

# Changelog

| Version | Date | Author | Comment |
| ------------- |-------------|-------------|-------------|
| V0.1 | 21.10.2020 | Timo Zaoral | created|
| V1.0 | 06.11.2020 | Timo Zaoral | changes after Review|
| V1.1 | 12.03.2021 | Timo Zaoral | tabels to Markdown| 
| V1.2 | 16.04.2021 | Timo Zaoral | new NF100| 

***

# 1. Goal <a name="Goal"/>
The Goal of this project is to improve the existing software [[1](#1)]. The software is to be tested for quality defects applying the typical use cases, paying attention to the usability and the "Look&Feel" of the user inter-face. Based on this, a usability concept will be developed and implemented.
Another point is the support of additional model interfaces and the possibility to use AML interface libraries. 
For the file extraction it should be possible to choose between the versions 2.15 and 3.0 of the CAEX output format.
# 2. Use Cases <a name="UC"/>
![image](https://user-images.githubusercontent.com/72601495/97709686-08932680-1abb-11eb-843c-918e6a4fdb15.png)

_Figure 1 UC.001_
## 2.1.	<UC.001> “Create device manually” <a name="UC1"/>
<table>
  <tbody>
    <tr>
      <td>Use Case’s Objective:</td>
      <td>Creating a device by inserting the data manually into the user interface</td>
    </tr>
    <tr>
      <td>System Boundary:</td>
      <td>Modelling Wizard for Devices Plugin</td>
    </tr>
    <tr>
      <td>Precondition:</td>
      <td>The user needs to have the specific data for the device</td>
    </tr>
    <tr>
      <td>Postcondition on success:</td>
      <td>The relevant data is displayed completely and correctly</td>
    </tr>
    <tr>
      <td>Involved Users:</td>
      <td>Each user of the AutomationML-Editor-Application with the Modelling Wizard for Devices Plugin</td>
    </tr>
    <tr>
      <td>Triggering Event:</td>
      <td>When the user has the need to add a device</td>
    </tr>
  </tbody>
</table>

## 2.2.	<UC.002> “Create interface or load interface from Library” <a name="UC3"/>

<table>
  <tbody>
    <tr>
      <td>Use Case’s Objective:</td>
      <td>Creating a device interface by inserting the data manually into the user interface. Or to add an interface from one of the existing libraries</td>
    </tr>
    <tr>
      <td>System Boundary:</td>
      <td>Modelling Wizard for Devices Plugin</td>
    </tr>
    <tr>
      <td>Precondition:</td>
      <td>The user needs to have the specific data for the device</td>
    </tr>
    <tr>
      <td>Postcondition on success:</td>
      <td>The user has submitted the specific data completely and correctly</td>
    </tr>
    <tr>
      <td>Involved Users:</td>
      <td>Each user of the AutomationML-Editor-Application with the Modelling Wizard for Devices Plugin</td>
    </tr>
    <tr>
      <td>Triggering Event:</td>
      <td>When the user has the need to add a device interface</td>
    </tr>
  </tbody>
</table>

## 2.3.	<UC.003> “View device data and device interface data” <a name="UC4"/>

<table>
  <tbody>
    <tr>
      <td>Use Case’s Objective:</td>
      <td>After at least one device was successfully added, the device data should be visible and editable on the user interface</td>
    </tr>
    <tr>
      <td>System Boundary:</td>
      <td>Modelling Wizard for Devices Plugin</td>
    </tr>
    <tr>
      <td>Precondition:</td>
      <td>The user added a device</td>
    </tr>
    <tr>
      <td>Postcondition on success:</td>
      <td>The user added at least one device successfully</td>
    </tr>
    <tr>
      <td>Involved Users:</td>
      <td>Each user of the AutomationML-Editor-Application with the Modelling Wizard for Devices Plugin</td>
    </tr>
    <tr>
      <td>Triggering Event:</td>
      <td>When the user has the need to view device data and device interface data</td>
    </tr>
  </tbody>
</table>

## 2.4.	<UC.004> “Reloading and editing an AML device description” <a name="UC5"/>

<table>
  <tbody>
    <tr>
      <td>Use Case’s Objective:</td>
      <td>Reloading a device to display and edit the device data on the user interface</td>
    </tr>
    <tr>
      <td>System Boundary:</td>
      <td>Modelling Wizard for Devices Plugin</td>
    </tr>
    <tr>
      <td>Precondition:</td>
      <td>There is an AMLX-package to reload</td>
    </tr>
    <tr>
      <td>Postcondition on success:</td>
      <td>The AMLX-package is correct and complete and not damaged in any way</td>
    </tr>
    <tr>
      <td>Involved Users:</td>
      <td>Each user of the AutomationML-Editor-Application with the Modelling Wizard for Devices Plugin</td>
    </tr>
    <tr>
      <td>Triggering Event:</td>
      <td>When the user has the need to edit an AML device description</td>
    </tr>
  </tbody>
</table>

## 2.5.	<UC.005> “Add Attachments for the Device” <a name="UC6"/>

<table>
  <tbody>
    <tr>
      <td>Use Case’s Objective:</td>
      <td>It is possible to add an Attachment to the object, such as a Manufacture Icon</td>
    </tr>
    <tr>
      <td>System Boundary:</td>
      <td>Modelling Wizard for Devices Plugin</td>
    </tr>
    <tr>
      <td>Precondition:</td>
      <td>The user has loaded or added a device</td>
    </tr>
    <tr>
      <td>Postcondition on success:</td>
      <td>The user has loaded or added at least one device successfully</td>
    </tr>
    <tr>
      <td>Involved Users:</td>
      <td>Each user of the AutomationML-Editor-Application with the Modelling Wizard for Devices Plugin</td>
    </tr>
    <tr>
      <td>Triggering Event:</td>
      <td>When the user has the need to add an Attach-ment on the Device</td>
    </tr>
  </tbody>
</table>

## 2.6.	<UC.006> “Format output as CAEX version 3.0” <a name="UC7"/>

<table>
  <tbody>
    <tr>
      <td>Use Case’s Objective:</td>
      <td>It is possible to output the file in CAEX 3.0</td>
    </tr>
    <tr>
      <td>System Boundary:</td>
      <td>Modelling Wizard for Devices Plugin</td>
    </tr>
    <tr>
      <td>Precondition:</td>
      <td>The user has loaded or added a device</td>
    </tr>
    <tr>
      <td>Postcondition on success:</td>
      <td>The user has loaded or added at least one device successfully</td>
    </tr>
    <tr>
      <td>Involved Users:</td>
      <td>Each user of the AutomationML-Editor-Application with the Modelling Wizard for Devices Plugin</td>
    </tr>
    <tr>
      <td>Triggering Event:</td>
      <td>When the user has the need to output the file in a newer or older version of CAEX</td>
    </tr>
  </tbody>
</table>

# 3. Non-functional Requirements <a name="NF"/>
In this chapter, the non-functional requirements are described and illustrated with figures.
## 3.1.	/NF10/ Overview <a name="NF1"/>
The entire space should be used to display the work area more clearly.

![image](https://user-images.githubusercontent.com/72601495/97447737-26805000-1930-11eb-8432-53e111255cac.png)

_Figure 9 NF10_

As shown in Figure 1, the area highlighted with a red cross should also be used.
## 3.2.	/NF20/ Load Attributes <a name="NF2"/>
When a file is loaded the attributes of the element should be displayed directly.

![image](https://user-images.githubusercontent.com/72601495/97448183-a9090f80-1930-11eb-8324-a3ad96ee80aa.png)

_Figure 10 NF20_

As you can see in Figure 2, when you load a file, the attributes are not displayed directly and you would have to press 2 clicks to display them.
## 3.3.	/NF30/ Application Load Toolbar <a name="NF3"/>
When you open the application for the first time, the right toolbar should not be on the right side as shown in Figure 3. It should be directly visible in the interface.
 
![image](https://user-images.githubusercontent.com/72601495/97448497-000ee480-1931-11eb-9a9b-ca0a2596a89c.png)

_Figure 11 NF30_
## 3.4.	/NF40/Application Load Window Sizing <a name="NF4"/>
When you start the application for the first time, it will be displayed very small, see Figure 4, but it should be displayed in full screen mode.
 
![image](https://user-images.githubusercontent.com/72601495/97448911-6e53a700-1931-11eb-86e4-b5e664c82480.png)

_Figure 12 NF40_
## 3.5.	/NF50/Rename Documents <a name="NF5"/>
The tab Documents from Figure 5 should be renamed to Attachments for better understanding.

![image](https://user-images.githubusercontent.com/72601495/97450103-a4ddf180-1932-11eb-9121-b59f4bf12890.png)

_Figure 13 NF50_
## 3.6.	/NF60/Resizable Rows <a name="NF6"/>
The size of the fields can be adjusted in height, which is unnecessary because line breaks are not possible.
 
![image](https://user-images.githubusercontent.com/72601495/97450803-67c62f00-1933-11eb-9071-42f998c19975.png)

_Figure 14 NF60_
## 3.7.	/NF70/Header Overview <a name="NF7"/>
An unnecessary grey field is displayed in the Header tab. This should be removed.

![image](https://user-images.githubusercontent.com/72601495/97452349-eec7d700-1934-11eb-9220-adef4c45c89c.png)

_Figure 15 NF70_
## 3.8.	/NF80/Design of the Button’s <a name="NF8"/>
In general, buttons are very difficult to recognize as such and do not have a uniform style.
 
![image](https://user-images.githubusercontent.com/72601495/97452448-0b640f00-1935-11eb-8938-0fa6bc727e8c.png) 
![image](https://user-images.githubusercontent.com/72601495/97452429-069f5b00-1935-11eb-85e2-5954cc6d3364.png)

_Figure 16 NF80_
## 3.9.	/NF90/Design of the Tab’s <a name="NF9"/>
As shown in Figure 9, tabs are displayed differently and are not delimited by edges. This should be made uniform.

![image](https://user-images.githubusercontent.com/72601495/97452607-34849f80-1935-11eb-9b35-88aa0de7552b.png)

_Figure 17 NF90_

## 3.10. /NF100/Code Quality <a name="NF10"/>
The code quality of the previous project should be improved.[[1](#1)]


# 4. Functional Requirements <a name="F"/>
In this chapter, the functional requirements are described and illustrated with figures.
## 4.1.	/F10/ Link to Manual <a name="F1"/>
The link under help/manual must be placed on a page that can be reached.
 
![image](https://user-images.githubusercontent.com/72601495/97452845-73b2f080-1935-11eb-9852-1de361b872ec.png)

_Figure 18 F10_
## 4.2.	/F20/ Add Button at Interfaces <a name="F2"/>
The Add button, as in Figure 11 for the interface view, is not necessary. Interfaces should always be added to the AML file by default.
 
![image](https://user-images.githubusercontent.com/72601495/97452959-92b18280-1935-11eb-99d3-397917755ed5.png)

_Figure 19 F20_
## 4.3.	/F30/Mechanical and Hydraulic Interfaces <a name="F3"/>
For the interfaces, not only electrical interfaces, but also the other connectors and interfaces of AutomationMLComponentStandardRCL and AutomationML-ComponentBaseICL should be available, e.g. mechanical and hydraulic interfaces.
 
![image](https://user-images.githubusercontent.com/72601495/97453069-ad83f700-1935-11eb-96e2-66f6c15269f6.png)

_Figure 20 F30_1_

![image](https://user-images.githubusercontent.com/72601495/97714866-fa94d400-1ac1-11eb-9a56-8aba7ee370f8.png)
![image](https://user-images.githubusercontent.com/72601495/97714766-dafdab80-1ac1-11eb-9633-d439861f656f.png)

_Figure 21 F30_2_

## 4.4. /F40/CAEX 3.0 Output <a name="F5"/>
The output format CAEX 3.0 should be implemented.

## 4.5.	/F50/Parameter Requirements <a name="F6"/>
As shown in Figure 14, other mandatory attributes should be highlighted in red. These are those required by the minimum rules for AML-DDs.

The following attributes are mandatory: 
Manufacturer, 
ManufacturerURI, 
Model,
DeviceClass,
ProductCode

![image](https://user-images.githubusercontent.com/72601495/97453561-27b47b80-1936-11eb-898e-177d127d86fb.png)

_Figure 22 F60_
## 4.6.	/F60/Delete Empty Fields <a name="F7"/>
Newly added empty fields remain even though they are empty and can be collected. This should be prevented. 

![image](https://user-images.githubusercontent.com/72601495/97453641-38fd8800-1936-11eb-9825-4019033c5f43.png)

_Figure 23 F70_
## 4.7.	/F70/Delete Button <a name="F8"/>
The "Delete" button under Generic Data and Interfaces is currently not working. The function to remove elements should be implemented.

![image](https://user-images.githubusercontent.com/72601495/97453741-516da280-1936-11eb-9e01-a09a6ec24a39.png)

_Figure 24 F80_

## 4.8. /F80/ Testability of AML device <a name="F9"/>
A created AML device should be validated by the AML Component Checker.[[2](#2)]

# 5. Bug Fixes <a name="B"/>
## 5.1.	[/BUG10/Generic Information Exception](https://github.com/DekaAthlos/TINF19C-ModellingWizard/issues/5) <a name="B1"/>
## 5.2.	[/BUG20/Electrical Interfaces Exception](https://github.com/DekaAthlos/TINF19C-ModellingWizard/issues/6) <a name="B2"/>
## 5.3.	[/BUG30/Generic Information Table Exception](https://github.com/DekaAthlos/TINF19C-ModellingWizard/issues/7) <a name="B3"/>
# 6. References <a name="Ref"/>
[1] https://github.com/Rajkumarpulaparthi/ModellingWizard <a name="1"/>

[2] https://amlcc.tarakos.de/Identity/Account/Login?ReturnUrl=%2F <a name="2"/>

Autor: Timo Zaoral