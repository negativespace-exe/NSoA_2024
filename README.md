# NSoA_2024
Analysis of National Survey of Artists, 2024 for Math 6400

**Data provenance:** National Opinion Research Center. National Survey of Artists, [United States], 2024. 
Inter-university Consortium for Political and Social Research [distributor], 2025-11-18. 
https://doi.org/10.3886/ICPSR39447.v1

Accessed through ICPSR, University of Michigan. URL: https://www.icpsr.umich.edu/web/NADAC/studies/39447/summary?tenant=icpsr&archive=nadac

## Repository Structure

```text
NSoA_2024/
├── analysis/
|   └── NoSA_cleaning_files/
|       └── figure-html/
|       └── libs/
|   └── exploratory_analysis_files/
|       └── figure-html/
|       └── libs/
|   └── gender_gap_files/
|       └── figure-html/
|       └── libs/
|   └── output/
|       └── artists_clean.rds (data subset)
|       └── artists_core.rds (data subset)
|       └── artists_dictionary.rds (searchable data dictionary)
|       └── q1_small.rds (data subset, question 1)
|   └── NoSA_cleaning.html (data cleaning process and exploratory analysis)
|   └── NoSA_cleaning.qmd (data cleaning process and exploratory analysis)
|   └── artists_data_dictionary.csv (compiled data codebook)
|   └── artists_survey.csv (complete dataset)
|   └── artists_survey.zip (compressed complete dataset)
|   └── exploratory_analysis.html (more exploratory analysis)
|   └── exploratory_analysis.qmd (more exploratory analysis)
|   └── gender_gap.html (gender gap analysis)  
|   └── gender_gap.qmd (gender gap analysis)  
├── codebooks/
|   └── data_dictionary.csv (raw compiled data dictionary)
|   └── sub-cdbk-2.txt (partial data dictionary)
|   └── sub-cdbk.txt (partial data dictionary) 
├──.gitignore
├── Initial Project Proposal (Google doc with original project idea)
└── README.md
```

**Data:** 
|   artists_survey.csv (complete dataset)
|   artists_survey.zip (compressed complete dataset)

**Analyses**
|   NoSA_Cleaning
|   exploratory_analysis
|   gender_gap

