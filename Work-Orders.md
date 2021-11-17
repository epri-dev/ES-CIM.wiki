# The Work Order Data Use Case

A work order refers either to the installation of a piece of equipment or to carrying out a maintenance operation on equipment that is already installed. Work orders may be broadly categorized into installation or construction orders, maintenance orders, trouble orders, outage orders and so on.

Some of the concepts that pertain to work orders include the following:

- assets – an asset is an item of equipment that may or may not be installed and in operation;
- crews – teams that are responsible for the installation or maintenance of items of equipment;
- materials – the supplies or tools necessary for installation or maintenance;
- work tasks – individual items of work during installation or maintenance.

The CIM currently provides little support for electrical generation. An example of the kind of information that is missing from the CIM is that there is currently no means to specify that a certain piece of equipment is installed inside a given building or plant; that is, there is no notion of an internal location. This makes it impossible to relate a particular work item to the location of a piece of equipment inside a plant. The CIM also provides no support for the kinds of non-electrical assets such as pumps, steam generators and so on that are typically found in a power plant.

Therefore, as part of the ES-CIM project, the CIM was extended to counter these deficiencies. This work was carried out in close cooperation with the team members of Part 6 of IEC Technical Committee 57 Working Group 14 who are responsible for developing and maintaining the portions of the CIM that are to do with work order management. The results of this cooperation have already been fed back into the standardization process and will appear in future editions of the CIM.

A maintenance order may be generated during a routine inspection or on the basis of a service schedule associated with a given piece of equipment. EPRI maintains the Preventive Maintenance Basis Database (PMBD) in which details of the items of equipment components installed at various nuclear power plants is kept. Among other aspects, this database may be used to generate maintenance orders based on the service schedules of the stored equipment. 

The PMBD has a proprietary interface and hence suffers from the same integration difficulties as do the CMA and SRMC databases. Therefore, it was decided to develop a CIM-compatible interface to the PMBD in a similar manner to these other databases.

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/BusinessWorkOrder.png)

Some of the more important CIM classes that pertain to work order management are as follows:

| Class              | Definition                                                                                                                                                                                                                                                      |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Asset              | A tangible resource of the utility, including power system equipment, various end devices, cabinets, buildings, and so on. The asset description places emphasis on the physical characteristics of the equipment fulfilling that role.                         |
| AssetContainer     | An asset that is aggregation of other assets such as conductors, transformers, switchgear, land, fences, buildings, equipment, vehicles, etc.                                                                                                                   |
| Crew               | A group of people with specific skills, tools, and vehicles.                                                                                                                                                                                                    |
| CrewAssignment     | The assignment of a particular crew for a particular work task.                                                                                                                                                                                                 |
| Document           | The parent class for different groupings of information collected and managed as a part of a business process. It frequently contains references to other objects, such as assets, people, and power system resources.                                          |
| Equipment          | The parts of a power system that are physical devices, electronic or mechanical.                                                                                                                                                                                |
| EquipmentContainer | An aggregation of other pieces of equipment                                                                                                                                                                                                                     |
| InternalLocation   | Description of location internal to a building including floor and room numbers.                                                                                                                                                                                |
| Location           | The place, scene, or point of something where someone or something has been, is, or will be at a given moment. It can be defined with one or more position points in a given coordinate system                                                                  |
| MaintenanceOrder   | A MaintenanceOrder is a WorkOrder for either maintenance, repair, or inspection generally of an asset or a facility.                                                                                                                                            |
| Procedure          | A documented procedure for various types of work or work tasks on assets.                                                                                                                                                                                       |
| ProcedureStep      |                                                                                                                                                                                                                                                                 |
| System             | A collection of things (e.g., equipment) within a generation unit that work together to perform a function.                                                                                                                                                     |
| TimeSchedule       | A description of anything that changes through time. Time schedule is used to perform a single-valued function of time. A time schedule may be periodic (hourly, daily, weekly, monthly, etc.), day of the month, by date, calendar (specific times and dates). |
| WorkOrder          | A WorkOrder is an authorization to perform a specific kind of work such as maintenance, repair, construction, or service work.                                                                                                                                  |
| WorkTask           | A task within a set of work.                                                                                                                                                                                                                                    |
| WorkTaskStep       | A single step within a WorkTask                                                                                                                                                                                                                                 |

A summary of these classes and their associations is shown in the figure at the bottom of the page. The beige boxes represent classes already present in the CIM. The blue boxes represent those classes that were added during this project. The green boxes denote enumeration sets; that is, sets of pre-defined values.

To evaluate the ability for the CIM (as extended) to meet the work order data use case requirements, the ES-CIM project also included the implementation of a Work Order Management Business Analysis and Testing (WOMBAT) test tool. This test tool is driven by an internal database so that it can respond to HTTP requests in a way that depends on the database state. This is in distinction to more conventional test tools that can only generate a static response.

An example sequence diagram illustrating how WOMBAT might be deployed in a “real-life” scenario is depicted in the sequence diagram at the bottom of the page. This illustrates a sequence that begins with a technician discovers a defect in a component in a power plant and leads up to a maintenance crew being notified accordingly. The steps are as follows:

**Step 1**. After discovering the defect, the technician uses a hand-held device to notify the WOMBAT web server accordingly.  
**Step 2**. The WOMBAT web server obtains a security access token authentication server.  
**Step 3**. The WOMBAT web server retrieves details of the component from the PMBD database.  
**Step 4**. Using the details of the component – for instance, the component’s service and maintenance schedules – the WOMBAT web server generates a work order.  
**Step 5**. The WOMBAT web server is updated to record the work order details.  
**Step 6**. The technician is informed that his defect report has been received and acted upon.  
**Step 7**. The WOMBAT web server sends the work order to a maintenance crew who are then dispatched to repair the component on site.

Throughout this set of interactions, steps 1, 3, 5, 6 and 7 may be accomplished by sending and receiving CIM-based messages. In step 3, the interaction between the WOMBAT web server and the PMBD necessitates the implementation of a corresponding CIM-adapter.

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/MaintenanceOrders.png)

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/WorkOrderSequence.png)
