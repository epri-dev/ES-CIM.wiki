This section will outline the process of creating a CIM Profile in CIMTool for an example ES-CIM use case. It will not go through the creation of an entire profile; rather it will go through the creation of the first part, since steps afterwards are fairly repetitive. An overview of CIMTool is provided in great detail in Section 8 of the [CIM Primer](https://www.epri.com/research/products/000000003002021840). Details for how to use CimConteXtor and Schema Composer are also provided in Section 14 of the CIM Primer. More details on CIMTool can be found either on its [wiki](https://wiki.cimtool.org/) or the [CIMUG documentation](https://cimug.ucaiug.org/Meetings/Oslo2014/Supporting%20Documents/CIM%20University/11-Using%20CIMTool.pdf).

### Requirements to Run CIMTool
CIMTool requires Java to run. This can work with either the official release of Java or the OpenJDK. Installing these is a prerequisite to using CIMTool. Please consult other guides for the installation of these.

### Starting up CIMTool
The release version of CIMTool comes with an executable called `CIMTool.exe` that launches a modified version of the Eclipse IDE. Like Eclipse, it will prompt you for a workspace name when launched. Using the default name or an original one is fine, just now what the workspace name is because its corresponding folder is named accordingly.

### From Enterprise Architect to CIMTool
In order to create a profile in CIMTool, the CIM must be exported from Enterprise Architect. CIMTool allows you to do this in two ways: directly import the `.eapx` file, or use a `.xmi` file. The latter will be described in this section.

1. In the `publish` tab of Enterprise Architect, select `Export XML` and then from the dropdown `Export XML for Current Package`.

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/ExportXML.png)

2. In the next dialogue, make sure the package is set to the top level so that all of the CIM is used. Name the filename and leave the radio button selection as XML 1.1. Then click `Publish` to set a few more options.

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/ExportXML2.png)

3. In the `Publish` menu, scroll down to select UML 1.4, and under `General Options` select Formal XML Output, Write Log File, and Unisys/Rose Format.

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/ExportXML3.png)

4. With step 3 complete, go ahead and click `Export` and wait for the model to finish exporting in a location of your choosing. Due to the size of the CIM, this step can take some time.

### Creating a New Profile in CIMTool
Creating a profile in CIMTool consists of importing the `.xmi` or `.eapx` file, naming the profile (this will result in the name of the root node for an XSD or JSON Schema), and selecting which elements, attributes, and relationships to include. This process is described in detail in Section 4 of the [CIM Primer](https://www.epri.com/research/products/000000003002021840), however, this section will detail how the Spectroscopy message as an example.

1. Create a new CIMtool project. In CIMTool, select File --> New --> CIMTool Project and name the project. This project name will not be reflected in the final schema.

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/NewProject.png)

2. Click `Next` and browse for the `.xmi` or `.eapx` file to import. By default, this will show `.eapx` files, so change the dropdown menu in the file explorer to `.xmi` if using an xmi. This menu also allows for the specification of a namespace for this schema. Since this is an extension and not a specific release version of the CIM, creating a completely different namespace is fine here. When done, click `Finish`

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/SchemaImport.png)

3. Now it is time to create the profile. In the Project Explorer, right-click `Project` --> New --> Other, and beneat the CIMTool folder select `CIMTool Profile`, then `Next`.

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/CIMToolProject.png)

4. Name the profile. Typically the profile name and Envelope Element Name will be the same, and the Namespace URI will also have the profile name at the end of the URI, shown in the picture below. Like before, this namespace can be changed from the default IEC namespace to something else due to the nature of these being extensions of the CIM.

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/EnvelopeName.png)

5. This will open up an `.owl` file for building out the profile, shown below. Adding classes can be done using the middle window in the picture below. Either navigate manually to the folder containing the desired class, or use the search button above to go directly to it.

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/OWLFile.png)

6. Add the root class. For Spectroscopy this will be `NuclearGenerationUnit`. Once selected, use the single left arrow to bring it in. The double left arrow will pull in everything in that class, which is typically far more than what is needed when building a profile.

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/ClassSearch.png)
![](https://github.com/epri-dev/ES-CIM/blob/main/Images/PulledClass.png)

7. Now it's time to designate `NuclearGenerationUnit` as the root class. Double click the class in the left window. This will bring up an empty space at first due to how the class was designed. In the list of tabs at the bottom of the screen, select Restriction and check the box for `Make this class concrete`. Set its cardinality to have at least 1 as well.

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/DesignateRoot.png)

8. Go back to the `NuclearGenerationUnit` Add/Remove tab (located at the bottom of the window), and check the box at the top for `Show superclass members`. Go all the way down to `IdentifiedObject` and ctrl+left-click `mrid` and `name`, then press the left arrow to bring them over. Congratulations! We now have a class with 2 attributes in it! 

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/ExpandSuperClass.png)

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/PulledAttributes.png)

9. Setting the cardinality of the attributes from mandatory to optional is next. Double click each one in `NuclearGenerationUnit`'s Add/Remove page. Alternatively, click the attributes from the Outline view in the far right window. The next page will bring up a button allowing the restriction of the attribute. Click that and a menu like step 7's will appear. This time, uncheck the `at least one` box to make it optional.

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/AttributeRestriction.png)

10. Now it's time to add the first class that `NuclearGenerationUnit` is associated with for this profile. Back on `NuclearGenerationUnit`'s Add/Remove page, find `Equipment` and bring it over, like in Step 6. If you've been following the pictures, instead of the text, at this point you will come across an error. The pictures show `NuclearGenerationStation` not `NuclearGenerationUnit`, and as a result the Equipment class will not appear. If this was done, simply use the Outline to go to the top level of the `.owl` file, select `NuclearGenerationStation`, and use the right arrow to return it.

11. When adding Equipment, an additional page will show up to bring in something other than the generic Equipment class. These are specialized classes of equipment that will not be used for this profile. Select the top level (Equipment) and the left arrow, then double click `Equipment` on the left window to add its attributes and class associations.

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/EquipmentSpecialization.png)

12. The rest of the profile creation process will repeat prior steps, adding classes and attributes as needed for the profile. The final result should look like the Outline view shown below

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/OutlineView.png)

13. This last step can actually be done at any step in the profile process. It would work best to do it early if it helps to view an XSD as it's being developed to make sure everything is being assembled properly. While at the top level of the `.owl` file, select `Profile Summary` and check the box for whatever output you desire for this profile (e.g. XSD, JSON Schema, HTML, etc.). Then click the Save or Save All button in CIMTool to not only save the project, but automatically generate these schemas based on what has been developed so far.

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/ProfileSummary.png)
