## Radiation Use Case

To maintain a safe environment for nuclear power plant personnel, it is essential to monitor ambient radiation conditions. Various government bodies have established regulations for personnel radiation exposure and these cover details such as the levels of particulates in the air, surface contamination and so forth. Radiation levels in a plant must be continually monitored to ensure compliance with these regulations. Radiation measurements can also be used to detect leaks.

EPRI maintains the Standard Radiation Field Monitoring and Characterization (SRMC) database. The SRMC database shares common data such as plant information as well as details related to refueling cycles and outages with the CMA database.

Similar to the process described for water chemistry, utilities periodically provide EPRI with Excel spreadsheets of radiation measurements. EPRI staff manually inspect these artifacts for issues and support staff then load the data from the spreadsheets into the database. As with the procedure for water chemistry, this is an error-prone process and requires substantial effort from both EPRI subject matter experts and EPRI member support staff when problems or inconsistencies appear in the data.

## Managing Overlapping Standards

One of the unique challenges of the Radiation Data use case is the existence of a domain-specific communication protocol called [N42](https://www.nist.gov/programs-projects/documentary-standards-iec-62755-standard-n42-data-format). N42 is used to communicate radiation data uniformly from different vendor sensors. Some of the data in the N42 message would be of interest to other domains and we therefore mapped certain fields from N42 to ES-CIM. To develop this mapping for N42, we followed this general process which could be applied to any overlapping standard:

1. Identify data elements in the existing standard that are of interest to other business domains.
2. Identify corresponding elements in the ES-CIM where present and define transformations if necessary (e.g. unitOfMeasure changes or splitting compound fields into 2 fields, etc.).
3. Where no ES-CIM field exists, extend the CIM.
4. Develop a mapping artifact to help developers translate from the existing standard to the ES-CIM. This could be a human-readable document, spreadsheet, or a technical document such as an XSLT (eXtensible Stylesheet Language Transformations) file.

The figure below illustrates the example of summary radiation data in the N42 standard being relevant to the ES-CIM data consumers.

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/VennDiagramES-CIM.png)

The table below shows examples of some of the mapped fields between ES-CIM and N42.

| ES-CIM | N42|
| ------ | ------ |
| MeasurementDevice.name| RadInstrumentIdentifier|
| Measurement.name | NuclideName |
| AnalogValues.value | Activity ÷ LiveTimeDuration |

Note that the last field represents a transformation from a total activity in N42 to a specific activity in ES-CIM, which requires a simple mathematical operation.

## Extending the CIM for the Radiation Data Use Case

From a modeling perspective, the radiation data use case is similar to the water chemistry use case. The messages definitions for radiation data collection are nearly identical to those for water chemistry and requires only a single new measurement type, RadiationDoseRateAnalog, to capture radiation exposure. This resulted in a significantly lower cost to develop than the water chemistry use case and demonstrates the cumulative nature of model development.

Radiation exposure is expressed in Röntgen Equivalent Man (or Rem) per unit time with the most common Unit of Measure being “Rem/hour” for areas around steam generators and “mRem/hour” for the reactor coolant loop piping. European operators more typically use Sieverts (Sv) where 1 Sievert is equivalent to 100 Rem.
  
The plant identifier (Plant ID) is a unique name given to an ED and identifies the sensor itself. This implies that, even before a sensor is installed, it has a Plant ID which is assigned by the utility. Because of these complexities, a new class MeasurementDevice was added to the CIM to track sensor inventories and to map specific dosimeters to each measurement. This is depicted in the figure below.

![](https://github.com/epri-dev/ES-CIM/blob/main/Images/RadiationMeasurementsUML.png)

