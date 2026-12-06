# BIOSTAT-721-Project-1  

## Project's purpose  
The purpose of this project was to analyze patient data by cleaning the data, summarizing the clinical findings, and creating a Table 1.  
  
## Data  
The data contain the following variables: 
- `MRN`: Medical Record Number - this is the unique number assigned to a patient by a hospital or healthcare network to track their medical history, test results, and diagnoses inside that system; there are 50 unique MRNs for 50 patients in this system.
- `Contact Date`: the date that the patient experienced their encounter (an office visit (chemo appointment), ED visit, or hospitalization); in this data set, we see a plausible range of visit dates from 9/9/2014 to 1/1/2017.
- `Encounter Type`: What type of contact a patient had with their medical team; for this data set, the two types of encounters were Office visit and Hospital Encounter.
- `Temperature`: The patient’s temperature recorded at the time of their encounter; in this data set, the patient temperatures range from 96.26 to 103.2 degrees F.
- `Distress Score`: a numerical measurement used to evaluate physical or psychological suffering, strain, or symptom burden that a patient is experiencing; in this data set, the distress score values range from 0 to 7, omitting NA values.
- `White Blood Cell Count`: a blood test that measures the total number of leukocytes (immune system cells) in a sample of blood; in this data set, the white blood cell counts range from 0.24 to 15.98.
- `Body Mass Index`: A screening tool used to estimate whether an adult is at a healthy weight relative to their height. In this data set, it appears that missing, unknown, or invalid data were coded as both NA and extremely negative values (-989); the max BMI is 45.91.
- `Date of Birth`: The birth date of the patient. In this data set, we see 50 unique birth dates for 50 unique patients, as well as a plausible range of birth dates from 1/11/1981 to 9/3/1988.
- `Race`: A social construct that categorizes people based on perceived physical characteristics such as skin color, hair texture, and facial features; in this data set, patients were categorized as being White, Black, or Other.
- `Financial Class`: A category used to group patients and insurance plans by their primary payment source; in this data set, patients were grouped as either belonging to a Private Financial Class or Medicare.
- `Ethnicity`: A cultural identity based on shared heritage, history, traditions, language, ancestry, and customs; in this data set, patients were categorized as either non-Hispanic or Hispanic.
- `Hypertension`: High blood pressure; in this data set, patients were either “Y” (yes) for hypertension or “N” (no).
- `Congestive Heart Failure`: A chronic, progressive condition in which the heart muscle is weakened or stiff and cannot pump enough blood to meet the body’s needs; in this data set, patients were either “Y” (yes) for congestive heart failure or “N” (no).
- `Diabetes`: A chronic metabolic condition that occurs when blood sugar (glucose) is too high because the body cannot produce enough and/or properly use insulin; in this data set, patients were either “Y” (yes) for diabetes or “N” (no).
  
## File Structure  
The repository contains the following files:
- `EncounterData-2.csv`, `PatientData-2.csv`: Raw data
- `README.md`: Project overview, data sources, file structure, and instructions for reproducing the analysis
- `Saya Zeleznik BIOSTAT 721 Project 1.Rproj`: R Project  
- `Zeleznik_Saya_Project1.Rmd`: R Markdown File  
- `Zeleznik_Saya_Project1.docx`: R Markdown output to Word document  
  
## Reproducibility  
In this project, I am running R version 4.5.1 (2025-06-13 ucrt) with tidyverse package version 2.0.0, dplyr package version 1.2.1, gtsummary package version 2.6.1, and flextable package version 0.10.3.  
  
To access the files, clone or download this repository from GitHub, open the `BIOSTAT-721-Project-1` project in RStudio, ensure that the two .csv files and `Zeleznik_Saya_Project1.Rmd` are located in the project directory, install/update any packages that are necessary, open `Zeleznik_Saya_Project1.Rmd` in RStudio, and select "Knit" to generate the Word report.  

The analysis will require the raw .csv files to clean the data and create the necessary summary tables. 

## Author & Date
Saya Zeleznik. October 12th, 2026. 
