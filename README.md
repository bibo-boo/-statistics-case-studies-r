# -statistics-case-studies-r

Course case studies from my Statistical Analysis class at San José State University (Fall 2026). Completed as a team of 5 students. I wrote the R code, the conclusions and recommendations.

## What's inside
| File | Topic | Methods |
|---|---|---|
| `case1_golf_balls.R` | Driving distance of two golf balls | Two-sample t-test, confidence intervals |
| `case2_drills.R` | Precision of two drills | Variance (F) test |
| `case3_sales_salary.R` | Sales position, experience, and salary | ANOVA |

## Key findings
- Golf balls: no significant evidence at α = 0.05 that the new ball travels less far (p ≈ 0.094). I recommended more testing to reduce the risk of a Type II error.
- Drills: the variance test (p = 0.0055) showed the T2005 is more precise than the AZ100.
- Salaries: position and experience each showed significant differences in ANOVA.

## Tools
R, readxl, base R statistics functions

## How to run
Open a script in RStudio, load the course data file (not included), and run the code.

## Note
These are textbook-based course exercises. Data and case descriptions belong to the course and textbook, so they are not included here.
