## Windows

###Prerequisites:



###Installation:
1. Install the [OpenNI sensor drivers](https://dl.dropboxusercontent.com/u/3685114/OpenNI_Nite_install/OpenNI-Windows-x86-2.2.msi)
2. Connect the Kinect sensor and run NiViewer to make sure everything works as expected
3. Download the [TNM_Ready Windows zip file](https://dl.dropboxusercontent.com/u/3685114/TNM_Release/TNM_Release.zip) and unzip it in a Windows environment.
4. Run TNM4.exe

###Start Populating new videos
The only video appearing will be our test1.oni. It is required to start the database.
Record 4 sessions and then run the Data/new_location.py script. It will remove the test.oni from the results and would allow a fresh start.

###Change the path for record (optional):
You can optionally save the records in a different directory (like a Dropbox dir) by editing the ``_recDir.json`` file in the ``Data`` folder and then renaming it to ``recDir.json``.