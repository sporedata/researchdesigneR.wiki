## General description

* The Healthcare Cost and Utilization Project (HCUP) is a group of healthcare databases and related software tools that includes the most extensive collection of longitudinal hospital care data in the United States, with information beginning in 1988. These databases enable research on the cost and quality of health services, medical practice patterns, access to healthcare programs, and outcomes of treatments at the national, state, and local market levels. This database is composed of data from:
   * Nationwide
      * National Inpatient Sample (NIS);
      * Kids’ Inpatient Database (KID);
      * Nationwide Ambulatory Surgery Sample (NASS);
      * Nationwide Emergency Department Sample (NEDS);
      * Nationwide Readmissions Database (NRD).
   * State-specific
      * State Inpatient Databases (SID);
      * State Ambulatory Surgery and Services Databases (SASD);
      * State Emergency Department Databases (SEDD).

* The American Hospital Association (AHA) is a hospital-level dataset designed to supplement the data elements in the SID, SASD, and SEDD databases. 


## Variable categories 
* HCUP
   * Inpatient care data. [Source](https://www.hcup-us.ahrq.gov/db/nation/nis/nisdde.jsp).
   * Kids' Inpatient Data. [Source](https://www.hcup-us.ahrq.gov/db/nation/kid/kiddbdocumentation.jsp).
   * Readmission data. [Source](https://www.hcup-us.ahrq.gov/db/nation/nrd/nrddde.jsp).
   * Ambulatory surgery data. [Source](https://www.hcup-us.ahrq.gov/db/nation/nass/nassdde.jsp).
   * Emergency department visits data, regardless of whether they result in admission. [Source](https://www.hcup-us.ahrq.gov/db/nation/neds/nedsdde.jsp).
<!--Ricardo, I don't know if I can leave these data dictionaries in the SD, so I put them here. I think they're useful, but I don't know if they're in the right place.-->

* AHA
<!-- @todo add  -->



## Linkage to other datasets

* HCUP and AHA are linked between themselves
* AHA can theoretically be linked to any dataset where the hospital name and city are mentioned, although that linkage might require the use of NLP and manual checking



## Limitations
* HCUP 
   * Not all data elements are available from every State, and not in all the years. 
   * Not all data elements in the NIS are uniformly coded across States.  
   * Patients cannot be longitudinally followed, except regarding readmission
* AHA
   * The linkage files are available for only a subset of HCUP Partners because not all of them release AHA identifiers. 

## Related publications

* [Healthcare Cost and Utilization Project (HCUP)](https://www.hcup-us.ahrq.gov/)
* [American Hospital Association (AHA)](https://www.hcup-us.ahrq.gov/db/state/ahalinkage/aha_linkage.jsp)


## SporeData data dictionaries
* [HCUP data dictionary](https://bitbucket.org/SporeDataServices/sddatadictionaries/src/master/HCUP/)
* [AHA data dictionary](https://bitbucket.org/SporeDataServices/sddatadictionaries/src/master/AHA/)
