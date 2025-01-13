# Platforms

This chapter describes the **creating**, **editing** and **searching** of platforms. The main window contains the search function, the list of available platforms (or the search results), the button for exporting the list of results and the Add button for creating new platforms.

![platform_overview](uploads/21643aadf9cd626235585681c9d2a64c/platform_overview.PNG)

## Search platforms

You have the option to search for platforms. There is a search field in the upper part for free entry of search terms. You may not see all platforms in the overall system. If you are not logged in, you can only see public platforms. After the login also internal platforms are visible. Private platforms can be seen by the creator only. The search results are displayed in tabular form in the lower part of the page.

### Extended search

In the Extended Search tab, you have the option for searching for specific attributes of the platforms. To do this, you can link search terms including a free text search. You also have the option of displaying only your own platforms via a checkbox.

![platforms_search_ext](uploads/d866a94748f6b5851b59dba35f311da0/platforms_search_ext.PNG)

### Export search results to list

You can export your (search-)list as a structured csv-file by clicking the small download button next to the number of search results. 
![image](uploads/fc6853c3a6b7d0c0603a0c1c75aa7476/image.png)

## Create new platforms

To create a new platform use the _New Platform_ -button at the top right corner and a new editing window will open. Here you have the opportunity to enter all relevant information about the platform. In some fields you can select from defined entries. In this fields entries can be searched for by entering search terms directly into the field.

### Basic data

The basic parameters of the platform are recorded in this field. There are fields that are mandatory and fields in which an entry is optional. In some fields, selection is required via a fixed selection list.

#### Permission group (list / mandatory)

UFZ:

This group comes directly from the [data project management module](https://webapp.ufz.de/dataproject). All data projects available to you as a user are displayed here. If you do not have a choice, you must first create a data project or have it created by your responsible person.

GFZ:

The SMS is connected to the HIFIS Virtual Organizations, so you can add groups there. You can also expose groups from the myprofile page using the "External use" checkbox:

![image](uploads/4a5374f42959a4472da81b490de7fe6b/image.png) 

You can find it on Groups > Management > (Select a group) > "External use".

#### Short name (free field/mantatory)

Give your platform a short name which is clear describing your platform. Avoid serial numbers within short name.

#### Long name (free field / optional)

In this field you can assign a meaningful name to your platform.

#### status (list / optional)

Here you can select a status for your platform that it has when the platform is created. When creating [Configurations](Configurations), the usage times and locations of the platform are also specified. The current status is displayed as a tag in the overview of the platforms.

#### platform type (list / optional)

The platform type specifies the general type of the platform (e.g. vessel or vehicle) and can be selected from a list. This allows a summary of platform groups to be achieved.

#### manufacturer (list / optional)

Specification of the manufacturer of the platform as a selection list. If you cannot find a suitable entry and want to create a new manufacturer entry, please continue reading the chapter [controlled vocabular curation process](CV-curation-process).

#### platform model (list / optional)

The model is a more detailed designation of a platform.

#### description (free text / optional)

Here you have the option of storing additional information about the platform. Please note that concrete attributes for specifying a platform are already varied available for selection and use these fields first.

#### website

Manufacturer's website for the platform. Please check the link before entering.

#### serial number

The unique serial number of a specific platform of a manufacturer/model.

#### Create a persistent identifier (check box / optional)

Information about the entity including the full name and email of the owner is stored at PID-service outside the SMS. After create a persistent identifier the handle is displayed in field PID in Platform Basic Data.

### Contacts

Contact persons (from the contact list) who can be assigned to the platform can be created here. Roles can be assigned to these people. The selection is made from a list.

### Parameters

You can add there settings for you platform that can be set by users or change over time.
The values of the parameters can be set in the "Actions" tab with a new "Parameter value change".

### Attachments

Here you have the possibility to upload related files (manuals, calibration certificates, pictures, etc.) to your platform. Links with further information about the platform can also be stored here.

### Actions

Actions allows you to create events that belong to the platform. Under the Create Action button you can select an action type.

After an (platform) action has been successfully created, it is displayed in the timeline of the action tab. All events of a platform can be traced chronologically here. When you click on an action, the entry opens and further information are displayed.

The following actions are currently implemented:

* Parameter Value Change
* Platform Maintenance
* Platform Application
* Platform Observation
* Platform Visit
* Software Update

## Edit platforms

To edit an existing platform, first click on the view button of the selected platform and then on the edit button of the window that now opens. Now you can make changes similar to the instructions under _create new platform_. Changes to the Basic Data page must then be saved using the Apply button.

## SensorML

Similar to devices, you can also show the SensorML data for a platform, so that it can be used as an OGC standard data exchange format used with other applications.

A click on the SensorML entry in the three-dot-menu next to the Edit button opens a dialog in that you can either show the SensorML in a new tab or download the file to your local computer.

## Archive platform

To delete an existing platform, click on the dots at the end of the entry in the search list and then on _archive_.\
![devices_clear_new](uploads/2f6d2199473e14d43a2cbb4c6453c18b/devices_clear_new.PNG)

You'll be asked to confirm the deletion by clicking _Archive_.

Archiving a platform is a "soft-deletion" of the platform. It will not be editable anymore, unless a user restores the platform. It will not be shown in the platform search by default - but there is an option for that in the extended search.

Public or internal platforms can only be archived by group administrators.

## Copy platforms

It is possible to copy existing platforms. These can then be used as a template for a new platform, for example. To do this, click on the three dots at the end of the entry in the result list and then on _Copy_.\
![devices_clear_new](uploads/ba62bab28f598d3da8c3dafa4232adf9/devices_clear_new.PNG)

A new window will open and you will be asked which entries you want to take over into new platform. You can select the corresponding fields in checkboxes and then click green _COPY_ Button on the top right corner. Or click _CANCEL_ to come back to platform list. As for devices the copy functionality doesn't copy the serial number, inventory number, persistent identifiers nor the actions associated with the source platform.