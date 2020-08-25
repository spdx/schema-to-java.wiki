# Google Summer of Code 2020 Project Work Submission

<img src="https://i.ytimg.com/vi/M-C-tBVc_g8/maxresdefault.jpg" alt="GSoC'2020" width="700" height="450" >

#


# Project Title
**Generate Java Model Classes from XML Schema**

**Student Details:** **Anisha Srivastava** **|** [GitHub](https://github.com/AnishaSrivastava1411) **|** [LinkedIn](https://www.linkedin.com/in/anisha-srivastava-5bb621177/)

**Mentors:** [Gary O'Neall](https://github.com/goneall) and [Rohit Lodha](https://github.com/rtgdk)


# Project Description
The project aimed at generating the Java Model Classes from proposed XML Schema files. This involved mapping the elements of XML Schema to members of a java class using the **JiBX** tool. Conversion is important for the sharing capability of the specifications. Importing packages and customization of JiBX enabled modification in generated classes which brought them closely similar to the existing Spdx-java-library.


# Work Overview
*  My first task was to generate the model classes from the schema. To do this the tool JiBX was used. The setup was created to install all plugins and dependencies for the project. It's "schema-codegen" plugins enabled conversion. The XSD file was added as an input and the output directory was changed to keep all relevant classes in a single directory for upcoming tasks. This successfully generated the classes.

* The upcoming tasks were major in customization of codes to make them more functional. To do this the JAR file was created to edit the Decorator methods of tool(JiBX). The numbers of JiBX methods and packages of eclipse and JiBX were used in the code.  This helped in modifying the respective Decorator class to complete every preferable customization.  The JAR created was later added as a dependency to the project to reflect changes of Decorator classes into generated model classes. The XML file was created to enforce customization over every class. This file required time to time modification as per the tasks. 

 **Global Customization:** 

This collectively customized the classes to be functional and utilizable. This included removal of schema snippets, enabled importing docs, and a preferred inline decorator in each generated class.

 **Specific Customization:** 

**A. For non-enum classes:**
1. Extended each class by a superclass: The classes which didn't have a predetermined superclass were extended by a common superclass, ModelObject.java. Since enums don’t extend any base class, in this task enums and non-enum classes were bifurcated.

2. Added of Constructors: The task was to add two parameterized constructors to each generated non-enum classes. Along with the invocation of super() in constructors to access the methods of the superclass.

3. Added getType() : A new method getType() was added to each class with String as return type and a block with the return statement.


**B. For Enums:**
1.  Generated methods of Enums:  Added an interface to the project directory which every Enum will implement. The methods were similarly added to the enums as I did for non-enum classes. A new method was added which invoked two other methods in its return statement. And last but not the least, modified enumeration values by removing Enum name from each value.


# Analysis of the model classes vs. the generated classes.

I did a detailed analysis of the generated classes and the existing classes to divide them into categories. This helped in understanding the difference and finding out the points that needed modification and customization.

**Here is the link of the spreadsheet:**   https://docs.google.com/spreadsheets/d/1r7jINx1hIE14F6YNHKjNO2usYdYr2MZOjNIlKEzOq-Y/edit?usp=sharing


# Details of my contribution

## Pull Request

**List of PRs:**  https://github.com/spdx/schema-to-java/pulls?q=is%3Apr+is%3Aclosed+author%3AAnishaSrivastava1411


## Commits

**List of Commits:**  https://github.com/spdx/schema-to-java/commits?author=AnishaSrivastava1411


## Issues Raised

**List of Issues:** https://github.com/spdx/schema-to-java/issues?q=is%3Aopen+is%3Aissue



# Acknowledgment

Contributing to SPDX had been an incredible journey. I would like to extend my sincere gratitude to my mentors Gary and Rohit, they were very responsive and I learned a lot while working with them. Also, I'm thankful to the community for providing me such a great opportunity.

**Thank you SPDX for an amazing GSoC 2020.**