# Summary

| **Metadata Type**            | **Statistics**                                                                |
|------------------------------|-------------------------------------------------------------------------------|
| MER Reference Indicators     |        79 reference indicators -- 216 unique definitions across FY16-20       |
| Data Elements                | 8,810 total: 8,033 defined in DATIM, 904 derived in PDH, with 127 overlapping |
| DATIM Category Option Combos |                                     11,125                                    |
| DATIM Indicators             |                                      764                                      |
| DATIM Code Lists             |                         125 code lists across FY16-20                         |

# Glossary

### _Reference Indicators_
**Definition:** 
Narrative descriptions of PEPFAR’s Monitoring, Evaluation, and Reporting (MER) indicators that are the basis for defining computable indicators, data elements, and their disaggregations.

PEPFAR publishes annual MER Guidance that provides narrative definitions for priority metrics in HIV service delivery and administration. Definitions include a name, description of formulas and disaggregations, examples of data to be collected, frequency of reporting.

**Example:**
TX_CURR
* Description: Number of adults and children currently receiving antiretroviral therapy (ART)
* Numerator: Number of adults and children currently receiving antiretroviral therapy (ART) Count the number of adults and children who are currently receiving ART.

### _Data Elements_
**Definition:** 
Data Elements represent the data reported by PEPFAR sites in DATIM entry forms.

There is also a special class of derived data elements defined in the PEPFAR Data Hub (PDH) that are calculated from data elements in DATIM. Derived data elements are otherwise the same as data elements in DATIM and use the same disaggregationsIn practice.

**Example:**
TX_CURR (N, DSD, KeyPop/HIVStatus): Receiving ART

* Description: Number of adults and children currently receiving antiretroviral therapy (ART)
* Code List Membership:
    * MER Results: Facility Based
    * MER Results: Facility Based - DoD ONLY

* PEPFAR Support Type: Direct Service Delivery

### _DATIM Indicators_

**Definition:**

DATIM Indicators are computable indicator definitions in DHIS2 that consist of a formula for calculation the indicator using data elements in DHIS2.

**Example:**

TX_CURR (N, DSD+TA, HIVStatus)

* Formula:
    * ( {[TX_CURR_N_TA]} + {[TX_CURR_N_DSD]} + {[TX_CURR_N_DSD_HIVStatus]} + {[TX_CURR_N_TA_HIVStatus]} ) / 1

### _Codelist_

**Definition:**

A codelist is a set of data elements and their disaggregates that correspond to a DATIM data entry form. Codelists are revised on a yearly basis along with the release of the updated MER guidance.

**Example:**

FY20 Community-based Code List (Zendesk)

* Contains 65 data elements related to the following Reference Indicators:
    * GEND_GBV, 
    * HRH_CURR
    * HTS_INDEX
    * and more.

### _Disaggregate / Category Option Combo_

**Definition:**

Data collection for a data element is broken down by multiple categories, which are combined to create disaggregates. For example, Age (categories = 10-14 and 15-19) and Sex (categories = Male and Female) create four disaggregates, as seen in the table below:
| 10-14, Female | 15-19, Female |
|---------------|---------------|
| 10-14, Male   | 15-19, Male   |

**Example:**

For Data Element TX_CURR (N, DSD, KeyPop/HIVStatus): Receiving ART, disaggregates include:
* FSW (Female Sex Worker), Positive   
* MSM (Men who have Sex with Men), Positive  
* PWID (Person Who Inject Drugs), Positive   
* People in prisons and other enclosed settings, Positive     
* TG (Transgender), Positive

### _Linkage_

**Definition:**

A linkage is a relationship from one data element, reference indicator, or DATIM indicator to another.

**Example:**

DATIM Data Element GEND_GBV (N, DSD, Age/Sex/ViolenceType) TARGET v3 is derived to PDH Data Element GEND_GBV_PhysicalEmotionalViolence (N, DSD) TARGET: GBV Care

### _Period / Fiscal Year_

**Definition:**

The Fiscal Year or Period represents the time range in which the data element, indicator, etc. applied for PEPFAR programming. Periods can be daily, monthly, quarterly, semi-annually, or annually.

**Example:**

FY20 represents PEPFAR’s Fiscal Year 20

FY17Q2 represents Quarter 2 of PEPFAR’s Fiscal Year 17

### _Funding Mechanism_

**Definition:**

Also known as Implementing Mechanism (IM), a funding mechanism is a PEPFAR funding obligation, such as a contract, grant, or cooperative agreement with a prime partner.

**Example:**

_PEPFAR-MOH align: MOH Data_ is a funding mechanism for PEPFAR’s MOH alignment work

# Metadata Sources

|                     **Source**                    |                            **Content**                            |          **Data Export Method**         |      **Last Updated**     |
|:-------------------------------------------------:|:-----------------------------------------------------------------:|:---------------------------------------:|:-------------------------:|
| PEPFAR MER Reference Guides v2.0-v2.4 (FY16-20)   | Reference Indicators                                              | Manual data entry                       | FY20                      |
| ZenDesk: DATIM Data Import and Exchange Resources | Codelists                                                         | Manual data entry                       | Data retrieved 2020-01-07 |
| DATIM DHIS2 (dev-de.datim.org)                    | Data Elements; DATIM Indicators; Category Option Combos; DataSets | DHIS2 metadata API                      | Exported 2020-06-11       |
| PEPFAR Data Hub (PDH)                             | Derived Data Elements                                             | Direct database extract (metadata only) | Exported 2020-01-11       |