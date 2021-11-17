In order to accommodate the use cases for heat transfer, water chemistry, radiation, and others, the Common Information Model (CIM) had to be extended to include new classes and attributes, while leveraging existing CIM classes where possible. These details are further described in the technical report [LINK FOR TECHNICAL REPORT 3002020923 HERE]. The purpose of this wiki is to describe the actual process of creating classes properly in Sparx Enterprise Architect. This is meant to be a high level overview. More details and rules can be obtained from the [CIM Modeling Guide](https://cimug.ucaiug.org/Model%20Manager%20Documents/Public/CIM%20Modeling%20Guide_v1.1.pdf).

## Creating Classes
Although the CIM is populated with multiple classes already, it is sometimes necessary to create entirely new classes. These can be completely standalone or inherit other classes such as IdentifiedObject. More often than not, IdentifiedOBject will always be a super class because it contains identifying information such as mrid, name, description, and the Names class. For a deeper dive into creating classes in the CIM, please see Section 4 of the [CIM Primer](https://www.epri.com/research/products/000000003002021840)The process of creating a class will be as follows:

1. Create a new class by right-clicking the package and selecting Add Element.

![](https://github.com/epri-dev/ES-CIM/blob/master/Images/Add_Element.png)

2. Name the class in the next dialogue, using the default options.

![](https://github.com/epri-dev/ES-CIM/blob/master/Images/Naming_Class.png)

3. Add the class to an existing diagram or create a new one.

![](https://github.com/epri-dev/ES-CIM/blob/master/Images/Add_Diagram.png)

4. Set up inheritance as needed. See Section 4's Inheritance section in the [CIM Primer](https://www.epri.com/research/products/000000003002021840). Common classes that might be inherited would be IdentifiedObject, Asset, Equipment, etc. Inherited classes retain all attributes of a parent class, plus potentially have some of their own. It is not a requirement that the new class have its own unique attributes, however, such as the Square class in the example of the CIM Primer.

### Assigning Attribute Types
In the Common Information Model, CIM versions of primitive types have been created. For example, integers, floats, booleans, etc. will have a corresponding class within the CIM. These can be easily recognized because they start with a capital letter. All of these classes are defined in the Basic Data Types diagram in the CIM, which is part of the IEC 61970 Base package. To assign these types to your class's attributes, you can either manually browse for them, or use EA's search tool to find and assign them. On the attributes `Type` dropdown, select `Select Type`, then `Search`, and enter in the field desired, shown below.

![](https://github.com/epri-dev/ES-CIM/blob/master/Images/Add_Type.png)

## Defining Associations and End Role Names
Section 4 of the [CIM Primer](https://www.epri.com/research/products/000000003002021840) details what associations are at a basic level, but does not go into detail on how they should be defined for the purposes of going from model to schema. When using tools such as [CimConteXtor](https://www.cimcontextor.net/) or [CIMTool](https://cimug-org.github.io/CIMTool/), associations must have an end role name assigned. Rule 197 of the [CIM Modeling Guide](https://cimug.ucaiug.org/Model%20Manager%20Documents/Public/CIM%20Modeling%20Guide_v1.1.pdf) states that "In instances where a CIM extension association role has multiplicity greater than 1, its role name
may be plural. This is allowed as a concession for backwards compatibility. For all new
associations it is recommended that end role names be expressed in the singular." Therefore since these extensions will be new, it is recommended that end role names be singular. These can be defined in the Properties of an Association, shown in the screenshot below.

![](https://github.com/epri-dev/ES-CIM/blob/master/Images/Add_EndRoleNames.png)

## Creating Enumerated Classes
Like adding CIM classes for primitive types such as integer, float, etc., creating enumerations takes a different approach from using the built-in enumeration class within Enterprise Architect. In the CIM, enumerated classes are added the same way as a regular class described above, however, its stereotype is changed to make it an enumerated class. Note the `EAUML` profile shown in the picture below. If this profile is not selectable from the dropdown menu, then the package was not created properly in Enterprise Architect, as different packages have access to different subsets of profiles. Note that enumerations will not show up properly in CIMTool without being defined in this way. Other tools such as CimConteXtor or Schema Composer may not have this limitation.

![](https://github.com/epri-dev/ES-CIM/blob/master/Images/Add_EnumerationStereotype.png)
