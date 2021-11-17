The ES-CIM Repo consists of software artifacts needed to create an ES-CIM web service (SOAP or REST) for multiple ES-CIM use cases. The folder structure is designed as follows:

-Images  
-Software Artifacts  
--CIMTool Artifacts for each use case  
--Use Case (multiple)  
---Sample Messages  
---REST-and-JSON  
---WSDLs  
----XSDs  
----Message XSDs  

Note that REST-and-JSON will include both an XSD and a JSON Schema. Even though the JSON Schemas are made with CIMTool and incorporate the draft IEC standard for JSON Schema, we recognize that some would prefer to use a recognized standard, or generate code from XSDs anyway, even if the message payload will be in JSON. The REST-and-JSON folder also contains HTML API documentation if desired to be hosted on a website for others to see. Unlike Swagger, this will describe the message payload only and not the various endpoints set up for the RESTful web service.
