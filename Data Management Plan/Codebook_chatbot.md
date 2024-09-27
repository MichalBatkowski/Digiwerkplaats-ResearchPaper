---
title: Codebook for the research paper "Aligning Chatbot Features with Industry Needs: A Comparative Study of User Expectations in Utilitarian and Hedonic Sectors for SMEs"
author: "Michal Batkowski"
date: "25/09/2024"
---

## Project Description
This study explores how consumers' expectations of chatbot features differ across utilitarian and hedonic industries. The research focuses on chatbot features such as input type, complexity, response time, task orientation, and social orientation, examining their influence on perceived usefulness, perceived ease of use, and ultimately, usage intention. The research aims to offer insights for SMEs, particularly those supported by DigiWerkplaats, to optimize chatbot design and user satisfaction based on industry type.

## Study Design and Data Processing
The research utilizes a mixed-method approach, including quantitative surveys and qualitative interviews. The surveys will be administered using Qualtrics and focus on consumer attitudes towards chatbots in utilitarian and hedonic sectors. Data processing includes basic descriptive statistics, correlation analysis, regression analysis, and thematic analysis for qualitative data.

## Data Collection and Cleaning

### Collection of the Raw Data
Data was collected using Qualtrics surveys distributed to participants from two different contexts: hedonic (e.g., entertainment) and utilitarian (e.g., banking). Each group answered a version of the survey tailored to their industry, addressing the same chatbot features (e.g., response time, interaction style) but within the respective business setting. Interviews were also conducted to gather qualitative insights.

### Notes on the Original (Raw) Data
No additional notes are available for the original raw data at this point.

## Creating the Tidy Data File

### Guide to Create the Tidy Data File
1. Download the raw data from Qualtrics.
2. Extract relevant variables from the survey and interview results.
3. Clean the data by removing incomplete or invalid responses.
4. Merge demographic data and survey responses into a structured dataset for analysis.
5. Export the cleaned data to a `.csv` file format.

### Cleaning of the Data
The cleaning process includes:
- Removing invalid or incomplete survey responses.
- Normalizing the responses for categorical variables like age, gender, and industry type.
- Handling any missing data by applying mean imputation or removing non-relevant cases.

## Variables

### Description of the Variables in the tidy_data.txt File
- **Dimensions of the dataset:** 100 respondents (estimated), each providing responses to approximately 30 questions.
- **Summary of the data:** The dataset includes both demographic information and survey responses concerning chatbot features in two industry settings (utilitarian and hedonic).
- **Variables present in the dataset:** Demographic information (age, gender, education, intent usage), chatbot feature perceptions (input type, complexity, response time, etc.), and user responses (perceived usefulness, perceived ease of use, usage intention).

### Variable 1: Age
- **Name of the variable:** `Age`
- **What the variable represents:** The age of the participant.
- **How the variable was measured:** Scale (continuous).
- **Class of the variable:** Numeric.
- **Unique values/levels of the variable:** 18-65 (values ranging from 18 to 65 years).
- **Unit of measurement:** Years.

### Variable 2: Education
- **Name of the variable:** `Education`
- **What the variable represents:** The level of education of the participant.
- **How the variable was measured:** Ordinal (e.g., high school, bachelor’s, master’s, Ph.D.).
- **Class of the variable:** Categorical.
- **Unique values/levels of the variable:** High school, Bachelor’s, Master’s, Ph.D.
- **Unit of measurement:** None (ordinal scale).

### Variable 3: Usage intention
- **Name of the variable:** `Intent_Usage`
- **What the variable represents:** The participant’s intent to use the chatbot.
- **How the variable was measured:** Scale (Likert).
- **Class of the variable:** Numeric.
- **Unique values/levels of the variable:** 1–5 (Likert scale: 1–Strongly disagree to 5–Strongly agree).
- **Unit of measurement:** None.

### Variable 4: Gender
- **Name of the variable:** `Gender`
- **What the variable represents:** Participant’s gender.
- **How the variable was measured:** Nominal.
- **Class of the variable:** Categorical.
- **Unique values/levels of the variable:** Male, Female, Other.
- **Unit of measurement:** None.

### Variable 5: Input Type
- **Name of the variable:** `Input_Type`
- **What the variable represents:** The type of input used by the chatbot (e.g., multiple choice or text input).
- **How the variable was measured:** Scale (Likert).
- **Class of the variable:** Numeric.
- **Unique values/levels of the variable:** 1–5 (Likert scale: 1–Strongly disagree to 5–Strongly agree).
- **Unit of measurement:** None.

### Variable 6: Complexity
- **Name of the variable:** `Complexity`
- **What the variable represents:** The complexity of tasks performed by the chatbot.
- **How the variable was measured:** Scale (Likert).
- **Class of the variable:** Numeric.
- **Unique values/levels of the variable:** 1–5 (Likert scale: 1–Strongly disagree to 5–Strongly agree).
- **Unit of measurement:** None.

### Variable 7: Response Time
- **Name of the variable:** `Response_Time`
- **What the variable represents:** The response time of the chatbot.
- **How the variable was measured:** Scale (Likert).
- **Class of the variable:** Numeric.
- **Unique values/levels of the variable:** 1–5 (Likert scale: 1–Strongly disagree to 5–Strongly agree).
- **Unit of measurement:** None.

### Variable 8: Task Orientation
- **Name of the variable:** `Task_Orientation`
- **What the variable represents:** The degree to which the chatbot is task-oriented.
- **How the variable was measured:** Scale (Likert).
- **Class of the variable:** Numeric.
- **Unique values/levels of the variable:** 1–5 (Likert scale: 1–Strongly disagree to 5–Strongly agree).
- **Unit of measurement:** None.

### Variable 9: Social Orientation
- **Name of the variable:** `Social_Orientation`
- **What the variable represents:** The degree to which the chatbot is socially oriented.
- **How the variable was measured:** Scale (Likert).
- **Class of the variable:** Numeric.
- **Unique values/levels of the variable:** 1–5 (Likert scale: 1–Strongly disagree to 5–Strongly agree).
- **Unit of measurement:** None.

### Variable 10: Perceived Usefulness
- **Name of the variable:** `Perceived_Usefulness`
- **What the variable represents:** The perceived usefulness of the chatbot by the user.
- **How the variable was measured:** Scale (Likert).
- **Class of the variable:** Numeric.
- **Unique values/levels of the variable:** 1–5 (Likert scale: 1–Strongly disagree to 5–Strongly agree).
- **Unit of measurement:** None.

### Variable 11: Perceived Ease of Use
- **Name of the variable:** `Perceived_Ease_of_Use`
- **What the variable represents:** The perceived ease of use of the chatbot by the user.
- **How the variable was measured:** Scale (Likert).
- **Class of the variable:** Numeric.
- **Unique values/levels of the variable:** 1–5 (Likert scale: 1–Strongly disagree to 5–Strongly agree).
- **Unit of measurement:** None.


## Sources
The following sources were used in the development of this research:
- Adamopoulou, E., & Moussiades, L. (2020). Chatbot technology: A state-of-the-art review. Journal of Artificial Intelligence Research.
- Davis, F. D. (1986). A Technology Acceptance Model for Empirically Testing New End-User Information Systems.
- Klein, K., & Martinez, L. F. (2022). The impact of anthropomorphism on customer satisfaction in chatbot commerce.

