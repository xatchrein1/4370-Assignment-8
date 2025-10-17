#Here is my R script
# 4370-Assignment-8

# Assignment 8: Data Handling in R
# Author: Yesenia Reinoso
# Date: 10/17/2025

# OBJECTIVES:
# - Read and write data files in R
# - Group and summarize data using plyr
# - Filter data using regular expressions
# - Export results to text and CSV formats

# RECAP: This was my 5x5 matrix from Assignment 6 (used here as the dataset)

# Create the custom matrix (copied from Assignment 6)
custom_matrix <- matrix(
  c(3,1,1,1,1,
    2,3,0,0,0,
    2,0,3,0,0,
    2,0,0,3,0,
    2,0,0,0,3),
  nrow = 5, byrow = TRUE
)

# I added names, sex, etc., to make it usable for this assignment
# Not sure if these values are super meaningful but it works for now
assignment6_df <- data.frame(
  Name = c("Alicia", "Brian", "Cindy", "David", "Irene"),
  Sex = c("F", "M", "F", "M", "F"),
  Grade = custom_matrix[,1],
  Age = c(20, 21, 22, 23, 24),
  Score = custom_matrix[,2]  # might use this later?
)

# Save this dataset as a text file so I can use it in step 1
write.table(
  assignment6_df,
  file = "assignment6_data.txt",
  sep = "\t",
  row.names = FALSE
)


#  ASSIGNMENT 8 STARTS HERE

# STEP 1: Import Assignment 6 Data

# choose file interactively (copied from instructions)
student6 <- read.table(file.choose(), header = TRUE, stringsAsFactors = FALSE)

# just checking what it looks like
head(student6)
str(student6)

# STEP 2: Compute mean of Grade by Sex

# Load the plyr package
# (had to install it first: install.packages("plyr"))
library(plyr)

# calculate group means (again, copied from the assignment)
gender_mean <- ddply(
  student6,
  "Sex",
  summarise,
  GradeAverage = mean(Grade, na.rm = TRUE)
)

# look at result
print(gender_mean)

# save to text file
write.table(
  gender_mean,
  file = "gender_mean.txt",
  sep  = "\t",
  row.names = FALSE
)

# double check it worked
file.exists("gender_mean.txt")  # should return TRUE


# STEP 3: Filter names containing “i” or “I”

# subset rows where the Name column contains "i" (case-insensitive)
i_students <- subset(
  student6,
  grepl("i", Name, ignore.case = TRUE)
)

# print filtered names to console to see what we got
print(i_students)

# save just the names to CSV
write.csv(
  i_students$Name,
  file      = "i_students.csv",
  row.names = FALSE,
  quote     = FALSE
)

file.exists("i_students.csv")  # hopefully TRUE


# STEP 4: Export full filtered dataset

# save the full i_students data frame to CSV
write.csv(
  i_students,
  file      = "i_students_full.csv",
  row.names = FALSE
)

file.exists("i_students_full.csv")  # should be TRUE if it worked



