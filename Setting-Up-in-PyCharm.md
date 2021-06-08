# Setting up in PyCharm

## 1. Open the project in PyCharm

`File > Open > Project-Fenrir`

Note: PyCharm should automatically prompt you to install the PyGame dependency on your system because of the import statements and requirements.txt file. You might be prompted to enter root password. By default it should be the windows login password of your machine unless you set it up when installing Ubuntu.

## 2. Ensure WSL is setup

WSL should be setup from Exercise 0 but you can check by opening **settings **then clicking **Python Interpreter** then the **gear icon** and **add...** 

Now click **WSL** and make sure the linux distribution is **Ubuntu 20.04** and the path is the follwing:

`/usr/bin/python3`

click **ok**

### 2. Update the Build Configuration

In the top toolbar you should see a text box with **Add Configuration...** click that.

Once the page opens click the **+** icon to add a configuration.

In the left directory list choose **Python**

Name your configuration, this is up to you I named mine **main**

You need to add the **fenrir **directory to the script path, just browse to the directory and choose **fenrir**. It should look something like this depending on where you saved the project folder:

`C:\Users\<user-name>\Desktop\game\Project-Fenrir\fenrir`

The python interpreter should be Python 3.8 and say Ubuntu.

Now click **ok**.

### 4. Test Build

**_Important you must run the xserver that you setup in exercise 0 or it will not connect to windows video drivers and will not work!!!_**

Click the Green play button and you should see a 400 x 400 black window. This means it is working and all dependencies are installed.





