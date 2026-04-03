# Machine Learning 1 final project

**Data Set**: https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset/data

**Stakeholder**: Chief Human Resources Officer (CHRO)

**The Business Problem**
Employee attrition is expensive. Research consistently estimates that replacing a single employee costs anywhere from 50% to 200% of their annual salary when you factor in recruiting, onboarding, lost productivity, and institutional knowledge walking out the door. For a company the size of IBM, even a modest reduction in attrition has seven-figure financial implications.
The CHRO's core problem is that attrition is currently reactive — HR only finds out an employee is leaving when they hand in their resignation. By that point it's too late. The question this project answers is: can we identify employees who are at high risk of leaving before they decide to go, and what is the profile of those employees?

**The Two-Part Analytical Story**
This naturally breaks into an unsupervised and supervised piece, which fits your rubric perfectly.
The unsupervised piece uses clustering (k-means or LCA) to discover distinct employee personas in the workforce — you're not predicting anything yet, just asking "who are our employees really?" You might find segments like young high-performers who feel underpaid, mid-career employees stuck in low-growth roles, or senior employees with high satisfaction and low flight risk. These segments become meaningful on their own as a strategic tool for HR.
The supervised piece then builds a predictive model (boosting, SVM, logistic regression, or LDA) using Attrition as the target variable, answering "given everything we know about an employee, how likely are they to leave?" You validate this with holdout sampling and report meaningful metrics beyond accuracy given the class imbalance.

**The "So What" for the CHRO**
The deliverable isn't just a model — it's an actionable framework. At the end you should be able to tell the CHRO something concrete like:
There are 3 distinct employee risk profiles your HR team should treat differently
Employees in Segment 2 (say, early-career, overtime-heavy, low job involvement) have a 3x higher attrition rate than the company average
The top predictors of attrition are overtime, years since last promotion, and monthly income relative to job level
Here is a prioritized list of current employees flagged as high-risk, and here are the retention levers most likely to work for each segment
That last point is the key value proposition — without this analysis, the CHRO is spending its retention budget uniformly across the workforce or only acting after exit interviews. With it, they can intervene early and surgically.

The output of this project contains:
* The HTML and IPYNB notebook of all python work done
* The PDF version of our presentation
* The PDF version of our paper, explaining the analytical methodology and results.
