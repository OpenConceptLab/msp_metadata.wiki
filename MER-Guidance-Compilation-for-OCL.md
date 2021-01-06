# Process for Compiling MER Guidance for Import into OCL
1. PEPFAR Monitoring, Evaluation, and Reporting (MER) reference indicators are released annually in a PDF document, providing narrative around the indicators to be reported by PEPFAR sites.
1. For each MER reference indicator (e.g. AGYW_PREV), there is a row in an import spreadsheet, which has columns for OCL attributes, including common concept attributes (e.g. Name, Description, and Concept Class) and extra attributes that are specific to MER (e.g. Numerator, Denominator, Period, and Indicator Group).
1. Text from the MER guidance PDF is copied and pasted into the reference indicator's row.  
     * Each MER Guidance section, such as "Reporting frequency" and "How to use" has its own column in the spreadsheet and thus has its own attribute when loaded into OCL.
     * PDF formatting is also reflected in the spreadsheet using Markdown formatting, which is added manually during extraction. 
     * Images from the MER guidance must be loaded using a different method, which is still to be determined.
1. The import spreadsheet is manipulated and loaded into OCL.