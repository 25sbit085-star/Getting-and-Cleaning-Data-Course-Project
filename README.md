Getting and Cleaning Data - Course Project

This project cleans the Human Activity Recognition Using Smartphones Dataset.

Files
- `run_analysis.R` - R script that cleans the data
- `Final_Data.txt` - Final tidy data set

How to Run
1. Download the UCI HAR Dataset and unzip it
2. Keep `run_analysis.R` in the same folder
3. Run the script in RStudio
4. It will create `Final_Data.txt`

What the Script Does
1. Merges training and test data
2. Extracts only mean and standard deviation measurements
3. Uses descriptive activity names
4. Labels variables with descriptive names
5. Creates a tidy data set with average of each variable for each activity and subject
