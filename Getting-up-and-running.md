* First, we need to set up a new virtual environment. In the dropdown box on the bottom right, go to **Configure->Settings->Project Interpreter**
* Click on the little gear icon and select **Add Local**
* Create a **New environment** and accept the default paths and settings. The default name is **venv**. 
* Check the box **Make available to all projects**. 
* Almost done. Last of all, we need to set the configuration. In your main workspace (the big one) find the dropdown box at the top. It will contain an option called **Edit Configurations**. Select it.
* Inside the window that just opened up, follow the instructions and click the green plus icon to create a new configuration.
* With PyCharm installed, open it and select **checkout from version control**. 
* Select **GitHub**.
* Git repository URL: https://github.com/ProjectFireCast/projectfirecast.git
* Parent Directory and Parent name fields should auto complete for you. Click the **Test** button to make sure the connection is ok.
* PyCharm will then begin the cloning procedure, which creates a local repository on your machine.
* When prompted, open the project. It will open to a fairly plain looking workspace.
* Your files are in the Project View. **Alt+1** to see them.
* We need to install the requirements for the project. Open a terminal with **Alt+F12**
* Type the following: `pip install -r requirements.txt`
* Almost done. Last of all, we need to set the configuration. In your main workspace (the big one) find the dropdown box at the top. It will contain an option called **Edit Configurations**. Select it.
* Inside the window that just opened up, follow the instructions and click the **green plus icon** to create a new configuration.
* Select **Django Server** from the menu that appears. 
* On the Right hand side give your config a **name**, and select your Project Interpreter from the dropdown menu. **Apply** and **OK**.
* Finally.you can run the project by clicking the Green Play Arrow icon up the top. It should give you a blue link down the bottom.Click it and your project will open in your default browser. You should see a rocket taking off and information about Django.
* Profit
