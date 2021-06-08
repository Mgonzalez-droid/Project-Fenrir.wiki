## 1. Ensure Python is installed on Windows. 

In class we installed it on wsl and that will not work for our use case.

You can check if you have python installed using git bash and entering the command:

* `python3 --version`

You should see:

* `Python 3.8.10`

_*If python is not installed you can download it [here](https://www.microsoft.com/store/productId/9MSSZTT1N39L)_


Ensure pip is working as well:

* `pip --version`

## 2. Install virtual Environment

Close git bash and open PowerShell as administrator(right-click and choose **Run as Administrator**)

You will need to set the following policy to allow scripts to run:

* `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
`

Next you can close Powershell and re-open it regular. No need for administrator anymore.

Navigate to the project directory (path/to/dir/Project-Fenrir/)

Once in the **Project-Fenrir** directory enter the following command in PowerShell:

* `python -m venv venv`

This creates a virtual environment in the directory.

Now run the following command to activate the virtual environment:
* `.\venv\Scripts\Activate.ps1`

You should see (venv) pre-pended to the command line.

Now you can run the following command to install the dependencies(arcade library):

* `pip install -r requirements.txt`

This should install arcade and all the dependencies associated with the library.

## 3. Test your install

From the root directory of the project (Project-Fenrir), enter the following command in PowerShell:
* `python3 fenrir`

A blank window should appear and this confirms you have installed all the correct dependencies and the virtual environment.`


## 4. Deactivate Virtual Environment

To close your virtual environment enter the following command in PowerShell:
* `deactivate`



Coming Soon(Setup in PyCharm)
