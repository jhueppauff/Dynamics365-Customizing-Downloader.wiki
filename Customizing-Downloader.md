# Customizing Downloader

## First use

If you open the Customizing Downloader the first Time, you will not see any repository.
Press the Create new Repository Button to initiate a new Repository.

![ConnectionManager](https://github.com/jhueppauff/Dynamics365-Customizing-Downloader/blob/master/Media/ConnectionManager.PNG)

Add your Connection string (See https://msdn.microsoft.com/en-us/library/mt608573.aspx, or Wiki Pages) and press the "Connect" Button

After the Connection was created the Window will close and you should see your first Repository.

## Download Customizings

Select your Repository and the Application will display (after a short waiting period) all **unmanaged** Solutions in the Grid.
Select those you want to Download and press Download.

In the new Window choose a Folder Path if you use this for the first time (on the secound time it will be filled automatically). Choose a empty Folder to avoid conflicts (Every folder with the same Name as a Downloaded Solution will be deleted)

![DownloadDialog](https://github.com/jhueppauff/Dynamics365-Customizing-Downloader/blob/master/Media/DownloadDialog.PNG)

Press Download to start the Download and extraction of the Solution.

Every Error will be reported in the Status Window