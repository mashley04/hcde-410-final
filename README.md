# hcde-410-final
Files for HCDE410 - Assignment A7

```
# A7 — AI use in College Students

**Dataset:** "Study habits and artificial intelligence use among university students: A proportionally stratified survey dataset"

**Source:** https://data.mendeley.com/datasets/mcwb2ppdsw/1

**Publisher:** Cristian Correa

**License:**  CC BY 4.0 licence - You can share, copy and modify this dataset so long as you give appropriate credit, provide a link to the CC BY license, and indicate if changes were made, but you may not do so in a way that suggests the rights holder has endorsed you or your use of the dataset. Note that further permission may be required for any content within the dataset that is identified as belonging to a third party. https://creativecommons.org/licenses/by/4.0/

**Dataset Reference:** Correa, Cristian (2026), “Study habits and artificial intelligence use among university students: A proportionally stratified survey dataset”, Mendeley Data, V1, doi: 10.17632/mcwb2ppdsw.1

**Project Summary:**
For this project I will be analyzing the relationship between student's self reported frequency use of AI for studying and cumulative GPA. I will also analyze if there are other factors that may affect a student's cumulative GPA based on this dataset.

**Files** 
- AI use in College Students.ipynb: Final Project Report / Code
-LICENSE: Code License
-README.md: Readme
-survey_cleaned_english: Original dataset
-survey_final: Final cleaned dataset used for this project.

**How to obtain survey_cleaned_english**
1. download zipped file from https://data.mendeley.com/datasets/mcwb2ppdsw/1
2. dataset is within study_habits_ai_proportional_survey_dataset folder

**Research Questions**
- What is the relationship between the student's frequency of AI use for studying and cumulative GPA? 
- Does the relationship between the student's frequency of AI use for studying and cumulative GPA differ depending on the student's procrastination frequency?
- What is the relationship between the number of AI tools used and cumulative GPA?
- What is the relationship between student's AI use frequencyfor studying and their opinion on of if AI use in academic task is fraud? (Understanding the opinion of AI usefulness and how much the student's use it)

**Resources Used**
- pandas
- numpy
- matplotlib
- scipy.stats

**How to Rerun**
- Import all sources above and run the code using the datasets provided. Each code section has code comments that explain what the line of code does.
- Tables that were created were used to confirm the graphs that were created.

**AI Acknowledgemnt**
I used Claude to create the codes for my data visuals, each prompt is within the markdowns below the codes.

**Limitations & Biases** 
- I am working with survey data meaning all results are self reported and may contain false information which is out of my scope. 
- There are limited data within my dataset with some variables having less users than others, this could skew the data. 
- For my postionality, I am a college student that is currently studying AI use and privacy, this can cause biases surrounding thinking AI use can harm college student's studying. I must take into consideration these biases when perform analyzation and only report on data that is presented from the dataset.