Configuration File is an excel spreadsheet which contains metadata information about all possible parameters to be received in telemetry from sources. We can call it a spacecraft database. 

### Facts

1. Each Source is associated with a Configuration File for each Mission sending data via that Source.
2. Configuration file is a spreadsheet uploaded to Mega Proxy and parsed to store its contents to the database. 
3. One configuration file can be assigned to multiple Sources.
4. Configuration File contains all possible parameters, Channel IDs (cid) for a specific mission. 
5. Configuration file is a spacecraft database which contains all possible parameters received from a particular source for a particular mission.
6. Configuration File maps cid’s arriving via the Source to Quindar ID’s (qid) and associated metadata like alarm and warning values to be stored in the database.
7. QID is an identification of a parameter containing platform, system, category and ID of the parameter, delimited by an “_”. Expression will be used to convert the raw data received from the source to actual data value.

### Configuration File Format
* This file should have a .xlsx extension. Sample file [here](https://github.com/AudacySpace/quindar-proxy/blob/master/server/uploads/Configuration/ASimA0.xlsx).
* The first sheet of the workbook should contain the contents (parameters with metadata).
* File must have the following columns. 
    * QID:  QID is an ID containing platform, system, category and ID of the parameter, delimited by an “_”.
    * description: Description describes the parameter and can contain some notes on it.
    * datatype: Output Datatype of the parameter; needs to be converted to this datatype before saving it in database. Example: Float, signed, unsigned
    * alarm_high: Highest value of the parameter after which the value is out of alarming bounds. 
    * alarm_low: Lowest value of the parameter below which the value is out of alarming bounds. 
    * warn_high: Highest value of the parameter after which the value is out of warning bounds. 
    * warn_low: Lowest value of the parameter below which the value is out of warning bounds. 
    * units: Unit of measurement of the parameter value.
    * expression: Expression will be used to convert the raw data received from the source to actual data value.

### File Upload Requirements
For a configuration file upload, below are the components required.  

* File with xlsx extension
* Source Name
* IP Address
* Mission Name
IP Address is the primary key  for the configuration file upload. If there is an existing configuration file for a particular IP Address, the contents are updated in the database, else added.

Validations mentioned in a table format below. For a failing validation, the user is prompted on the UI.

|Component | Required | Validation |
| -- | ----- | ----- |
| File | Yes | Should have xlsx extension |
| Source Name | Yes |  |
| IP Address | Yes | Should be a valid IPv4 address |
| Mission Name | Yes |  |


## Aggregator File
Aggregator File is a CSV file needed to parse the telemetry data from source. This file is uploaded as an attachment to a mission specific configuration.

### Facts
* A mission will have different aggregator files(CSV file containing parameter name(QID) and corresponding bit length) to identify and parse different telemetry beacons.
* Each aggregator file has parameters which are a subset of parameters in the configuration file.
* A beacon ID represents an aggregator file. To be specific, Aggregator File defines a list of parameters along with their bit length in a CSV file, which corresponds to a telemetry beacon.
* This file is needed to split the bit stream received from gateway proxy into parameter values as per the bit length given and assign parameter names to it.

Aggregator files are uploaded on Mega Proxy as a supporting file with the main configuration file for a particular mission and source.

### Aggregator File Format
* This file should have a .csv extension. Sample file [here](https://github.com/AudacySpace/quindar-proxy/blob/master/server/uploads/Configuration/SimA0Agg.csv).
* File must have the following columns. 
    * Parameter:  Parameter here refers to QID.
    * Bits: Length of the parameter.

### File Upload Requirements
For an aggregator file upload, below are the components required.  

* File with csv extension
* Beacon ID

ID(Beacon ID) is the primary key  for the aggregator file upload. If there is an existing aggregator file for a particular configuration, the contents are updated in the database, else added.

Validations mentioned in a table format below. For a failing validation, the user is prompted on the UI.

|Component | Required | Validation |
| -- | ----- | ----- |
|File |	Yes | Should have csv extension, contain two columns for every row (Parameter and Bits), have numeric value in "Bits" column
|ID | Yes | Should be a "number" datatype
