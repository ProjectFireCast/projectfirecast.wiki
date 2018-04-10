### Virtual Environment setup
* Create a JetBrains Account with your student email, once done verify and then apply for the student license. Once all done download the full version of Pycharm
* While waiting for the download, go to python website and download that as well.
* With PyCharm installed, open it. You should get a small splash window with options on the right hand side.
* First, we need to set up a new virtual environment. In the dropdown box on the bottom right, go to **Configure->Settings->Project Interpreter**
* Click on the little gear icon and select **Add Local**
* Create a **New environment** and accept the default paths and settings. The default name is **venv**. 
* Check the boxes **Make available to all projects** and **Inherit global site-packages**. Apply and OK.
### Cloning the repo
* Time to clone the repo. Back on the original welcome screen, select **checkout from version control**. 
* Select **GitHub**.
* Git repository URL: https://github.com/ProjectFireCast/projectfirecast.git
* Parent Directory and Parent name fields should auto complete for you. Click the **Test** button to make sure the connection is ok.
* PyCharm will then begin the cloning procedure, which creates a local repository on your machine.
* When prompted, open the project. It will open to a fairly plain looking workspace.
* Your files are in the Project View. **Alt+1** to see them.
### Project settings and requirements
* Make sure your project is using the virtual environment you just created. Go to **File->Settings->Project:projectfirecast->Project Interpreter** and make sure your interpreter is selected from the dropdown menu. **Apply** and **OK**.
* We need to install the requirements for the project. Open a terminal with **Alt+F12**
* Type the following: `pip install -r requirements.txt`
* Almost done. Last of all, we need to set the configuration. In your main workspace (the big one) find the dropdown box at the top. It will contain an option called **Edit Configurations**. Select it.
* Inside the window that just opened up, follow the instructions and click the **green plus icon** to create a new default configuration.
* Select **Django Server** from the menu that appears. 
* On the Right hand side give your config a **name**, and select your Project Interpreter from the dropdown menu. **Apply** and **OK**.
* Finally.you can run the project by selecting your config name from the dropdown and clicking the green play icon up the top. It should run manage.py and give you a blue link to localhost down the bottom.
* Click the link and your project will open in your default browser. You should see either: a rocket taking off and information about Django, or a simple html page with a Welcome to Project FireCast message.
* Profit?
