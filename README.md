# Python-Based-Admission-Management-Merit-Ranking-System
This project automates the admission process at Symbiosis using Python. It stores applicant data, filters candidates by cut-off, calculates weighted merit scores, ranks applicants, and simulates seat allocation. It also analyzes demographics, ensuring a scalable, accurate, and transparent system.
## Methodology 
1. Problem Decomposition 
The admission process was divided into smaller tasks — data storage, filtering, merit calculation, ranking, admissions, 
and visualization — each tested independently. 
2. Data Representation 
Applicant details were stored using lists and dictionaries, enabling structured handling of attributes like scores, 
domicile, and gender. 
3. Functional Approach 
Major tasks (merit calculation, ranking, plotting) were implemented as separate functions with docstrings for clarity, 
ensuring modularity and reusability. 
4. Application of Python Constructs 
 Conditionals applied admission rules (cut-offs, scholarships). 
 Loops & list comprehensions handled filtering and aggregation. 
 sorted() ranked candidates efficiently. 
5. Merit Score Calculation 
A weighted formula was used: SNAP 50%, GE 20%, PI 20%, WAT 10%, with bonus points for work experience. 
6. Admission Simulation 
The ranked list allocated seats: top N candidates marked as Admitted, the rest as Waitlisted. 
7. Data Analysis and Visualization 
 State-wise and gender distributions were computed. 
 Matplotlib generated pie/bar charts for interpretability. 
 Modular plotting functions reduced redundancy. 
8. Code Review and Optimization 
 Compared loops vs. list comprehensions for efficiency. 
 Improved readability via variable names, comments, and PEP8 compliance. 
 Modular functions reduced duplication. 
9. Testing and Validation 
 Sample input datasets verified functionality. 
 Edge cases (e.g., tied scores) were tested. 
 Outputs were validated against manual calculations. 
