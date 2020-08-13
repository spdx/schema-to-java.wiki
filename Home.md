# Google Summer of Code 2020 Project Work Submission

<img src="https://i.ytimg.com/vi/M-C-tBVc_g8/maxresdefault.jpg" alt="GSoC'2020" width="700" height="450" >

#

**Student:** Anisha Srivastava (@AnishaSrivastava1411)

**Project Title:** Generate Java Model Classes from XML Schema

# Project Description
The project aims at generating the Java Model Classes for proposed XML Schema files. This involves mapping the elements of XML Schema to members of a java class using the tool, JiBX which enables conversion. Conversion is important for the sharing capability of the specifications. Importing packages and customization of JiBX enabled modification in generated classes which brought them closely similar to the existing Spdx-java-library.

# Work Overview
*  My first task was to generate the model classes from the schema. To do this JiBX tool was used. The setup was created to install all plugins and dependencies for the project. It's "schema-codegen" plugins enabled conversion. The schema was added and the output directory was changed to keep all relevant classes in a single directory for upcoming tasks. This successfully generated the classes.

* The upcoming tasks were major in customization of codes to make them more functional. To do this the JAR file was created to edit the Decorator methods of tool(JiBX). The methods of JiBX were reused in the code to add more data members and methods in classes. The modification in respective Decorator class only enabled the preferable customization. The JAR created was later added as a dependency to the project to reflect changes of Decorator classes into generated classes. The XML file was created to enforce customization over every class. This file required time to time modification as per the tasks. 

 **Global Customization:** This collectively customized the classes to be functioning and utilizable. This included removal of schema snippets enabled importing docs, a preferred inline decorator in each generated model class.

 **Specific Customization:** 