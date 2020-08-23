# Google Summer of Code 2020 Project Work Submission

<img src="https://i.ytimg.com/vi/M-C-tBVc_g8/maxresdefault.jpg" alt="GSoC'2020" width="700" height="450" >

#

# Project Title
 Generate Java Model Classes from XML Schema

**Student Details:** **Anisha Srivastava** **|** [GitHub](https://github.com/AnishaSrivastava1411) **|** [LinkedIn](https://www.linkedin.com/in/anisha-srivastava-5bb621177/) **|** [Email-Id](anishasrivastava1411@gmail.com)

**Mentors:** [Gary O'Neall](https://github.com/goneall) and [Rohit Lodha](https://github.com/rtgdk)

# Project Description
The project aims at generating the Java Model Classes for proposed XML Schema files. This involves mapping the elements of XML Schema to members of a java class using the tool, JiBX which enables conversion. Conversion is important for the sharing capability of the specifications. Importing packages and customization of JiBX enabled modification in generated classes which brought them closely similar to the existing Spdx-java-library.

# Work Overview
*  My first task was to generate the model classes from the schema. To do this JiBX tool was used. The setup was created to install all plugins and dependencies for the project. It's "schema-codegen" plugins enabled conversion. The schema was added and the output directory was changed to keep all relevant classes in a single directory for upcoming tasks. This successfully generated the classes.

* The upcoming tasks were major in customization of codes to make them more functional. To do this the JAR file was created to edit the Decorator methods of tool(JiBX). The methods of JiBX were reused in the code to add more data members and methods in classes. The modification in the respective Decorator class only enabled the preferable customization. The JAR created was later added as a dependency to the project to reflect changes of Decorator classes into generated classes. The XML file was created to enforce customization over every class. This file required time to time modification as per the tasks. 

 **Global Customization:** 
This collectively customized the classes to be functioning and utilizable. This included removal of schema snippets, enabled importing docs, and a preferred inline decorator in each generated model class.

 **Specific Customization:** 

**A. For non-enum classes:**
1. Extended each class by a superclass: The classes which already don't have superclass were extended by a common superclass, ModelObject.java. Since enums don’t extend any base class, in this task enums and non-enum classes were bifurcated.

2. Added of Constructors: The task was to add two parameterized constructors to each generated non-enum classes. Along with the invocation of super() to the methods of the superclass.

3. Added getType() : A new method getType() was added to each class with String as return type and a return statement.


**B. For Enums:**
1.  Generated methods of Enums:  Added interface to the directory which every Enum will implement. The methods were added to the enums in a similar fashion as did for non-enum classes. A new method was added which invoked two other methods in its return statement. And last but not the least, modified enumeration values by removing Enum name from each value.


# Details of my contribution

## Pull Request

**Merged:**

- [x] PR1   https://github.com/spdx/schema-to-java/pull/1
- [x] PR2   https://github.com/spdx/schema-to-java/pull/2
- [x] PR3   https://github.com/spdx/schema-to-java/pull/3
- [x] PR5   https://github.com/spdx/schema-to-java/pull/5
- [x] PR6   https://github.com/spdx/schema-to-java/pull/6


**Open:**

- [ ] PR9  https://github.com/spdx/schema-to-java/pull/9 

 ## Issues Raised

- [x] Issue1   https://github.com/spdx/schema-to-java/issues/7
- [x] Issue2   https://github.com/spdx/schema-to-java/issues/8

## Commits

**List of Commits:**  https://github.com/spdx/schema-to-java/commits/master



# Acknowledgment

Contributing to SPDX has been an incredible journey. I would like to extend my sincere gratitude to my mentors Gary and Rohit, they were very responsive and I learned a lot while working with them. Also am thankful to the community for providing such a great opportunity.

**Thank you SPDX for an amazing GSoC 2020.**

