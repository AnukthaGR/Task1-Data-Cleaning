# Data Cleaning Task - Mall Customers Dataset

Dataset: Mall_Customers.csv

##  Objective
To perform data cleaning on the Mall Customers dataset by identifying and fixing missing values, duplicate records, and invalid data entries.

##  Errors Introduced / Found

- Missing values in numerical columns
- Duplicate rows present in dataset
- Invalid age values (negative numbers in some cases)
- Inconsistent or noisy data entries

##  Error Summary

- Age: Missing values present  
- Annual Income (k$): Missing values present  
- Spending Score (1–100): Missing values present  
- Duplicate Rows: Present in dataset  
- Invalid Age Values: Negative values detected  


##  Data Cleaning Steps Performed

- Filled missing numerical values using mean
- Removed duplicate rows using `drop_duplicates()`
- Removed invalid age values (Age < 0)
- Verified dataset after cleaning
- Checked missing values and duplicates after cleaning

##  Tools Used

- Python  
- Pandas  
- Jupyter Notebook  


##  Conclusion

The dataset was successfully cleaned by handling missing values, removing duplicates, and correcting invalid entries. The cleaned dataset is now ready for further analysis or machine learning tasks.
