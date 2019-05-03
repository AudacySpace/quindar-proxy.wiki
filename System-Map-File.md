System Map files are a combination of two files, an image file and a JSON file, to display the sub systems of a mission in Quindar UI.

## Facts
* Each mission can have more than one system map file.
* System map file is a combination of two files
    * Image of the subsystem
    * Contents file which contains position/coordinates of the components to display telemetry values
* A system map is a functional diagram of a system displaying different sub system details.

## System Map File Format
### Image File
* This file should have a .jpg extension. Sample file [here](https://github.com/AudacySpace/quindar-proxy/blob/master/server/uploads/SystemMap/systemmap.JPG).
* File should not be empty

### Contents File
* This file should have .json extension. Sample file [here](https://github.com/AudacySpace/quindar-proxy/blob/master/server/uploads/SystemMap/systemmap-contents.json).
* File should not be empty
* File contains
    * id - unique id for each box/data content on the system map. 
    * coords - contains properties of position, top, left to be used in styling of the value box on the map.

## File Upload Requirements
For a system map file upload, below are the components required.  

* Image Name
* Mission Name - Dropdown showing the current missions in the system
* Image file with jpg extension
* Contents file with json extension

Validations mentioned in a table format below. For a failing validation, the user is prompted on the UI.

|Component | Required | Validation |
| -- | ----- | ----- |
|Image File | Yes | Should have jpg extension |
|Contents File | Yes  |	Should have json extension, should not be empty | 
|Image Name |	Yes	 | Should not have special characters and be unique |
|Mission Name |	Yes | |	 