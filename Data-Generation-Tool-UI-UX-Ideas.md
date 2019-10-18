## SCREEN 1
![](https://github.com/SFDO-Sprint-2019-Philadelphia/DataGenerationTool/blob/master/Assets/Screen%201.JPG)
* Need basic intro/explantory text that explains to user what the tool will do
* If user is logged into Production, need to dispay big flashing message directing them to log out and log into their Sandbox
* When button is clicked, tool will pull org metadata, which informs what appears on Object Selection Screen

## SCREEN 2
![](https://github.com/SFDO-Sprint-2019-Philadelphia/DataGenerationTool/blob/master/Assets/Screen%203%20Cropped.JPG)
* All standard and custom objects in org will display with checkboxes
* When object is selected, two options will appear:
   * Generate all permutations based on selected criteria
   * Generate _#_ records

## SCREEN 3
![](https://github.com/SFDO-Sprint-2019-Philadelphia/DataGenerationTool/blob/master/Assets/Screen%203-1.jpg)
* For each object selected in previous screen, user will then specify field criteria
* Record Type Selection will always display
* All required fields on the object will display
* Fields of following field types will be available to set as criteria:
  * Picklist
  * Multiselect Picklist
  * Checkbox

## CONDITIONAL SCREEN 3A
![](https://github.com/SFDO-Sprint-2019-Philadelphia/DataGenerationTool/blob/master/Assets/Screen%203A.JPG?raw=true)
* Logic - only display this screen if User selected the "Generate all permutations based on selected criteria" for any object(s) on Screen 2
* For each object and field(s) selected on Screen 2, user will indicate whether or not the field should be included in specific permutation of data set the tool generates

## SCREEN 4
![](https://github.com/SFDO-Sprint-2019-Philadelphia/DataGenerationTool/blob/master/Assets/IMG_8750.jpg)
* Message displays to confirm generated data will be added to Sandbox
* Button - GENERATE MY DATA!

## SCREEN 5
![](https://github.com/SFDO-Sprint-2019-Philadelphia/DataGenerationTool/blob/master/Assets/Last%20Screen.jpg)
* Include link to download ZIP file
* Display Status Message and Error Log (if applicable?)
  * Status messaging should include:
    * Number of records created for each Object
    * _What else?!_