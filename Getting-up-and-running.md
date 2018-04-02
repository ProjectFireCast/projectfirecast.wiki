* With PyCharm installed, open it and select **checkout from version control**. 
* Select **GitHub**.
* Git repository URL: https://github.com/ProjectFireCast/projectfirecast.git
* Parent Directory and Parent name fields should auto complete for you. Click the **Test** button to make sure the connection is ok.
* PyCharm will then begin the cloning procedure, which creates a local repository on your machine.
* When prompted, open the project. It will open to a fairly plain looking workspace.
* Your files are in the Project View. **Alt+1** to see them.
* We need to install the requirements for the project. Open a terminal with **Alt+F12**
* Type the following: `pip install -r requirements.txt`
* Now we need to set up a new virtual environment. Go to **File->Settings->Project:projectfirecast->Project Interpreter**
* Click on the little gear icon and select **Add Local**
* Create a **New environment** and accept the default paths and settings. Apply and OK.
* Almost done. Last of all, we need to set the configuration. In your main workspace (the big one) find the dropdown box at the top. It will contain an option called **Edit Configurations**. Select it.
* Inside the window that just opened up, follow the instructions and click the green plus icon to create a new configuration.

