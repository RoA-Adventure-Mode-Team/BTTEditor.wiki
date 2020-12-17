To start editing a new Break the Targets stage, you must first create a project for your character. This page will walk you through the process.

# Creating a Project File
To start, select the Create New Project option from the File menu. This will create a new file dialog which should automatically start in your workshop folder. If it does not, navigate to the workshop folder through the file dialog.
![](https://i.imgur.com/9uAJvbW.png)

From this point, create a new .btts file in the root folder for the workshop character you want to create for. If you do not create the project in this location, many features of the editor will not work correctly.

# Importing an Existing Stage
Once you've created a new project, you may also want to import an existing BTT stage which is not in the .btts format. The BTT Editor contains a tool for importing stage data, which can be found by right clicking on the project in the projects list, and selecting "Import Rooms from Room Data". This will bring up a new window where you can paste the stage data code from an existing character, which can be used as a starting point for a new stage.
![](https://i.imgur.com/8fVq11d.png)

The relevant section of code is found in update.gml after the line 'if get_btt_data{'
Please only copy and paste the room_add function into the import dialog.
![](https://i.imgur.com/whCInZr.png)

Additionally, earlier versions of the BTT example code contained multiplication, however, the import dialog can't parse arithmetic, so you may need to manually replace these values.

_for example, if your stage data contained 163*16, you would replace that with 2608_