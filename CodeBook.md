CodeBook

Project Description
This CodeBook describes the tidy data set `Final_Data.txt` created from the Human Activity Recognition Using Smartphones Dataset.

Variables

*1. subject*
- Participant ID
- 1 to 30

*2. activity*
- Activity performed by the subject
- WALKING, WALKING_UPSTAIRS, WALKING_DOWNSTAIRS, SITTING, STANDING, LAYING

*3 to 68. Measurements*
- 66 variables, average of mean and standard deviation measurements
- Example: TimeBodyAccelerometerMeanX, TimeBodyAccelerometerStdX, FrequencyBodyAccelerometerMeanX
- Time domain signals start with `Time`, Frequency domain signals start with `Frequency`
- `Mean` = mean value, `Std` = standard deviation
- `X`, `Y`, `Z` = 3-axial signals

Data Processing
1. Merged training and test data
2. Extracted only mean and std measurements
3. Used descriptive activity names
4. Labelled variables with descriptive names
5. Created tidy data set with average of each variable for each subject and activity

Tidy Data Set
- 180 rows (30 subjects x 6 activities)
- 68 columns (subject + activity + 66 measurements)
