Timeline File is an excel file needed to parse the mission timeline and save it in the database to be displayed in Quindar UI. 

## Facts
* Each mission will have a single timeline file.
* Timeline File is used for mission planning and tracking.
* It contains different events and timeframe for each event during the mission.

## Timeline File Format
* This file should have a .xlsx extension. Sample file [here](https://github.com/AudacySpace/quindar-proxy/tree/master/server/uploads/Timeline).
* File should contains two sheets named "Sheet1" and "Sheet2"
* Sheet1 contains the event name, its information and the group it belongs to. File must have the following columns.
    * eventname: Name of the event.The eventname is the eventgroup_actualeventname.Eg: A0_Launch is the eventname where A0 is the eventgroup and Launch is the actual eventname.
    * eventinfo: Description of the event
    * eventgroup: Group to which this event belongs
* Sheet2 contains the timeframes with start time, end time, metadata for each event delimited by comma(,) inside curly braces on each row with event name being the column header.Eg: {2018-02-01T09:42:00,2022-02-01T09:42:00Z,Mission duration}.Here the first element inside the curly braces is the start time of the event in UTC format, the second element is the end time of the event in UTC format and the last element is the metadata or any description related to the event.This metadata can be visible on hover on the event in the timeline qwidget.

## File Upload Requirements
For a timeline file upload, below are the components required.  

* File with xlsx extension
* File Name
* Mission Name - Dropdown showing the current missions in the system

Mission Name is the primary key for the timeline file upload. If there is an existing timeline file for a particular mission, the contents are updated in the database, else added.

Validations mentioned in a table format below. For a failing validation, the user is prompted on the UI.

|Component | Required | Validation |
| -- | ----- | ----- |
| File | Yes | Should have xlsx extension |
| Mission | Yes	 | |
| File Name | Yes | Should not have special characters in the name |
