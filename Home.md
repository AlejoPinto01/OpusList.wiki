# Test cases
## Test Case 1
Clone and Build
### Description
Build the project. Clone the github repository to a local folder. Open the project in NetBeans. Clean and Build.
### Expected output
BUILD SUCCESSFUL
### Actual output
BUILD SUCCESSFUL
### Pass
Yes

## Test Case 2
Read
### Description
Load the data from obres.json and show them in the UI.
The JList is a JList<Obra>
### Expected output
The data of every obra is shown in a line of the JList.
### Actual output
The data of every obra is shown in a line of the JList.
### Pass
Yes

## Test Case 3
Insert with image.
### Description
Insert a new record into the obres.json using the UI. Show the Insert Obra dialog. Introduce the required data. Insert the data in the internal memory structure. Include an image for the user profile loaded from your local drive. Save the data to the obras.json.
### Expected output
A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.
### Actual output
Insert dialog opened. Adds obras to list. Saves list to json file. Image file is not created.
### Pass
No

## Test Case 4
Insert without image.
### Description
Insert a new record into the obres.json using the UI. Show the Insert Obra dialog. Introduce the required data. Insert the data in the internal memory structure. DO NOT Include an image for the user profile loaded from your local drive: Use the default image. Save the data to the obras.json.
### Expected output
A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.
### Actual output
A new record is added to the obras.json. Only the image name is saved to the json file but there’s no default image and the image is not copied or showed.
### Pass
No

## Test Case 5
Launch Update dialog with double click.
### Description
In the main view, double click an item.
### Expected output
The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.
### Actual output
Nothing happens.
### Pass
No

## Test Case 6
Launch Update dialog from menu and search an item.
### Description
Launch Update dialog. Insert a valid registre number in the search TextField.
### Expected output
The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.
### Actual output
It will update the obra with the corresponding registre but the fields will remain empty.
### Pass
No

## Test Case 7
Launch Update dialog from menu and search an item.
### Description
Launch Update dialog. Insert an invalid or non-existing registre number in the search TextField.
### Expected output
An info message appears.
### Actual output
Launch Update dialog. Insert an invalid or non-existing registre number in the search TextField but no info message is shown
### Pass
No

## Test Case 8
Test Update.
### Description
From the Update dialog with valid data, modify any info. Click Update. Click Save.
### Expected output
The corresponding entry in the json file has been modified with the new data. If the image has been modified the corresponding image file must have been overwritten or deleted.
### Actual output
The corresponding entry in the json file has been modified with the new data. The image is not loaded or modified because the image is never copied to the folder.
### Pass
No

## Test Case 9
Test Delete.
### Description
Open the delete dialog. Select an Obra from the ComboBox. 
### Expected output
A ComboBox<Obra> shows all the obras.
### Actual output
A ComboBox<Obra> shows all the obras.
### Pass
Yes

## Test Case 10
Test Delete button.
### Description
With a selected Obra, press Delete. Press Save.
### Expected output
When delete is pressed the Delete dialog closes and returns to the main view. The JList in the main view updates and the deleted obra is not shown. The Obra is not present in the obras.json. If the obra has an associated profile image, the .jpg file is deleted.
### Actual output
Nothing happens.
### Pass
No

## Test Case 11
Insert nulls
### Description
Insert with blank properties.
### Expected output
When trying to insert a new obra with empty TextFields an error dialog or message dialog should apear.
### Actual output
When clicking the Insert button a new obra is added with blank properties.
### Pass
No

## Test Case 12
Reload list
### Description
Update the list from the main form when any CRUD action is perfomrmed.
### Expected output
When a CRUD dialog is closed the list is reloaded with the new obras data.
### Actual output
The list only updates when the program is restarted.
### Pass
No# 

# Naming
9

# DRY
8