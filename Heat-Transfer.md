# The Heat Transfer Use Case
Optimizing the thermal performance of a power generation unit is key in deriving the maximum economic benefit from its operation. Measurements such as the ones listed in the table below indicate how efficiently the generation unit is operating and are used to help optimize plant performance. 

This use case involves making requests for and replying with data describing the overall heat transfer measurements taken at one or more measurement points at a set of power plants. The specific kinds of heat transfer measurements to be taken and communicated are shown in the following table:

| Measurement Fields                         | Unit        |
|--------------------------------------------|-------------|
| Generator Gross Active Power               | MW          |
| Generator Gross Power                      | MBtu / hour |
| Generator Gross Reactive Power             | MVar        |
| Steam Generation System Blowdown Flow      | Mkg / hour  |
| Steam Generation System Energy Output      | MBtu / hour |
| Steam Generation System OutputMass Flow    | Mkg / hour  |
| Steam Generation System Output Pressure    | psi         |
| Steam Generation System Output Temperature | K           |

## The Heat Transfer Use Case

The CIM extensions required to accommodate this use case are shown in the figure below. The classes depicted in white are the classes belonging to the original version of the CIM and those in blue are the ones that were added to the CIM as part of this project.

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/HeatTransfer.png)
