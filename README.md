# Read and Write Excel Data
### Date: 6-9-2025
### Name: Pranavesh Saikumar
### Regno: 212223040149

## AIM:
To read data from an Excel file and write it to another Excel file using UiPath Studio.

## Procedure:

Step 1. Open UiPath Studio and create a new Process project.

Step 2. Define two variables: sourcePath (for input Excel file) and destPath (for output Excel file).

Step 3. Drag Excel Process Scope and select the sourcePath.

Step 4. Inside it, use Read Range activity to read the data into a DataTable variable dt.

Step 5. Drag another Excel Process Scope and select the destPath.

Step 6. Inside it, use Write Range activity to write the DataTable dt into the new Excel file.

Step 7. Save the workflow.

Step 8. Run the process to copy data from the source Excel to the destination Excel.

## Workflow:

<img width="627" height="561" alt="image" src="https://github.com/user-attachments/assets/eb707118-4f02-494b-8b59-dc890f890757" />

<img width="662" height="576" alt="image" src="https://github.com/user-attachments/assets/6f4970c1-9c29-4913-b382-d27027194e43" />

## Output:

<img width="1222" height="462" alt="image" src="https://github.com/user-attachments/assets/f90965c5-98ad-45ca-b2c4-e5d2c4f78bd9" />

<img width="1511" height="513" alt="image" src="https://github.com/user-attachments/assets/568286ab-c273-47fd-8567-182f0d5964eb" />

## Result:
Thus, data is read from an excel file to another using UiPath Studio successfully.
