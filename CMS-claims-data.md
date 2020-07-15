## General description
* CMS manages Medicare, the US health insurance program for older people, and those who qualify for Social Security Administration disability benefits. The CMS data can be linked to non-CMS data (US Census, cancer registries, Medicaid, the Social Security death index, and American Hospital Association data). 
* The advantages of CMS data are that they are population-based, not subject to recall bias, and can be linked to [NCHS]() population health surveys to expand the analytic potential of both data sources. 

## Variable categories 
* Carrier - Carries claims are non-institutional claims, however, this does not mean that they are outpatient claims. 
* Durable Medical Equipment - ;
* Home Health - The Home Health Agency (HHA) has data for home health services. The information contained in this file includes:
   * Number and date of visits, type of visit (skilled-nursing care, home health aides, physical therapy, speech therapy, occupational therapy, and medical social services);
   * ICD-9 or ICD10 diagnosis;
   * HHA provider number
   * Beneficiary demographic information. An HHA bill may cover services provided over a period of time, not a single day. Because the claim total payment amount is repeated on every record associated with a claim, sort the file on patient_id, year, claim_id and rec_count. Keep the first record in the sort (if first claim_id).
* Hospice;
* Inpatient;
* Outpatient - The outpatient file contains data from institutional outpatient providers (hospital outpatient departments, rural health clinics, renal dialysis facilities, outpatient rehabilitation facilities, comprehensive outpatient rehabilitation facilities, community mental health centers). The information contained includes:
   * diagnosis and procedure codes;
   * dates of service; 
   * Reimbursement amounts, 
   * Facility provider number;
   * Revenue center codes and beneficiary demographic information. 
   * ICD-9 or ICD-10 procedure codes, the reporting of these codes. Although, since 2000, services from the outpatient bill have been captured from CPT/HCPCS codes and from the revenue centers. Definitions for revenue center codes may be obtained by contacting ResDAC or CMS directly.
* Skilled Nursing Facility.

For more details [here](https://www.cms.gov/Research-Statistics-Data-and-Systems/Files-for-Order/LimitedDataSets/StandardAnalyticalFiles).

## Limitations
* CMS data are collected for the purpose of making healthcare payments, and not for research, there are limitations to the data that you should consider when analyzing;
* Only includes a diagnosis documented via the International Classification of Diseases, Ninth Revision (ICD-9) or ICD-10codes, difficult to assess surgical complications;
* There is no physiological or biochemical patient information, such as vital signs, laboratory test results, and pathology results;
* There are no timestamps during a hospital stay. This can limit the study of how care progresses or when events and complications occur during hospitalization;
* Lack of data on uncovered services or benefits and managed care enrollee information. This limits the evaluation of outpatient utilization patterns;
* The data are derived from billing data, allowing inconsistent documentation for comorbidity and severity.
* Researchers using the Home Health Agency data need to be aware of changes over time in how CMS codes HHA services.

## Related publications

* [Practical Guide to Surgical Data Sets: Medicare Claims Data](https://jamanetwork.com/journals/jamasurgery/article-abstract/2677720)

## SporeData data dictionaries

* [Medicare claims data dictionary](https://bitbucket.org/SporeDataServices/sddatadictionaries/src/master/CMS/)
