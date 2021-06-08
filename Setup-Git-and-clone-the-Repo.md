# Setting Git and SSH Keys
You will need to setup ssh keys to push to the remote repo without logging in each time. This will streamline the committing process associated with git.


## 1. Install Git


Because we are using windows with out wsl we need to explicitly install Git on our windows machines.

Git can be downloaded and installed [Here](https://git-scm.com/downloads) (choose Windows 10)

Just choose the default options when installing and launch **git bash** when completed.

## 2. Add SSH Keys

Create your key

* `ssh-keygen -t ed25519.pub`

Next you will be prompted with the following line **Press Enter**

* `> Enter a file in which to save the key (/c/Users/you/.ssh/id_ed25519_sk):[Press enter]
`

Next enter a passphrase for your key. **Be sure to remember this passphrase or you will have to do this again**. You can leave it empty as well. You will do this twice.

The following command in git bash will copy the contents of your key to your clipboard as seen the tutorial linked below:

 * `$ clip < ~/.ssh/id_ed25519.pub `

_*This will not work if you did not choose the default location as mentioned above_

Now follow the instructions at [This Link](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) to add that key to your account.



## 3. Clone the Repo
From a directory where you would like to clone the project enter the following command in git bash:

* `git clone git@github.com:Mgonzalez-droid/Project-Fenrir.git`

You will be prompted to enter the password for your ssh key you defined earlier.


That is it now your repo is setup with ssh keys on your machine and you will be able to move on to the next step of installing the Virtual Environment.


Next you can follow the steps [Here](https://github.com/Mgonzalez-droid/Project-Fenrir/wiki/Setting-up-the-Virtual-Environment) to setup the virtual environment and install dependencies.




