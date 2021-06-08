# Setting up in PyCharm

## 1. Ensure you have started your VM

Open PowerShell and navigate to **Project-Fenrir** directory and enter this command:

`.\venv\Scripts\Activate.ps1`

## 2. Open PyCharm

### 1. Open new project with our directory

``**File > New Project**``

In the location text box click the folder to browse to the directory **Project-Fenrir**

### 2. Update the interpreter 

First open settings: 

`**File > Settings**`

We need to setup the global python interpreter because the wsl python interpreter will not work.

Go to:
`**Project:Project-Fenrir > Python Interpreter**`

Click the **gear icon** next to python interpreter text box and click **add...**

On the left side choose **System Interpreter**

You should see something like the following in the the text box:

`C:\Users\<user-name>\AppData\Local\Programs\Python\Python38\python.exe`

If not click the arrow and select the system python interpreter. Be sure it is not the wsl ubuntu interpreter.

Click **OK** and you should now see this interpreter path above as your python interpreter.

Click **OK** again

### 3. Setup Build Config

In the top toolbar you should see a text box with **Add Configuration...** click that.

Once the page opens click the **+** icon to add a configuration.

In the left directory list choose **Python**

Name your configuration, this is up to you I named mine **Main**

You need to add the **fenrir **directory to the script path, just browse to the directory and choose **fenrir**. It should look something like this depending on where you saved the project folder:

`C:\Users\<user-name>\Desktop\game\Project-Fenrir\fenrir`

No click ok.

### 4. Test Build

Click the Green play button and ensure Main or whatever you named your build config is in the text box. If it worked you should get the blank window.



