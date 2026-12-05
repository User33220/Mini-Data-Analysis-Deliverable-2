This repository makes inferences on the database hcmst.
It also tests these inferences using hypothesis tests.

Files:
 - .gitignore
 - mini-data-analysis-deliverable-2.qmd
 - Mini-Data-Analysis-Deliverable-2.Rproj
 - README.md
 
 The questions asked in this repository are "Is there a relationship between the amount that couples flirt with each other and the duration of a relationship?" and "Does this relationship differ by age?"
 This repository uses many graphs and a hypothesis test to test these questions.
 This repository also uses the package "here" to both read and write files.
 
## Generative AI Statement 

Generative AI (ChatGPT) was used to help me complete  this assignment in the following way. 

I took the flirts_with_partner column and I turned the categorical variables into binary.
The "never" values I made 0, and the "every_day" values I made 1.
In Task 3.1 Part 2, I was trying to create a boxplot for both 0 and 1 each, but the graph would just merge the two variables into a single boxplot.
I tried to debug for a while before I went to ChatGPT.
ChatGPT made me realize that if I want two separate boxplots, I should keep flirts_with_partner as a categorical variable instead of 0 and 1.
Therefore, the "never" values I made "Never," and the "every_day" values I made "Every Day."

I affirm that Generative AI was not used to generate text, code, or comments for my assessments.