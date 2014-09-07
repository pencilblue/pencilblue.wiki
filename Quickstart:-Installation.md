**Jump to:**
* [Windows](#user-content--windows-installation)
* [Mac](#user-content--mac-installation)
* [Linux](#user-content--linux-installation)

# ![](http://i.imgur.com/B1Di09j.png?1) Windows Installation
### Download and install Node.js
1. In the browser, go to http://nodejs.org/download and download the latest version of the Node.js Windows msi installer for your processor type.
2. Run the downloaded msi installer file and follow the instructions in the install program.

### Download and install MongoDB
1. In the browser, go to http://www.mongodb.org/downloads and download the latest version of the MongoDB Windows msi installer for your processor type.
2. Run the downloaded msi installer file and follow the instructions in the install program.

### Install the PencilBlue command-line interface tool
1. Open a command prompt as an administrator ([Microsoft how to](http://technet.microsoft.com/en-us/library/cc947813(v=ws.10).aspx)).
2. Run ```npm install -g pencilblue-cli``` to install the command-line interface through [NPM](http://npmjs.org).

### Install and Run PencilBlue
1. Once pencilblue-cli is installed, in the command prompt window, cd to the directory that you want the PencilBlue directory to install to.
2. Run ```pencilblue install [directory]``` where directory is the name of the folder you want PencilBlue to be installed to. Follow the instructions.
3. cd to the directory you installed PencilBlue to and run ```pencilblue start```
4. You should now be able to navigate to your install of PencilBlue through the URL you specified in the install.

# ![](http://i.imgur.com/bnQ2lN3.png?1) Mac Installation
### Download and install Node.js
1. In the browser, go to http://nodejs.org/download and download the latest version of the Node.js Mac pkg installer.
2. Run the downloaded pkg installer file and follow the instructions in the install program.

### Download and install MongoDB
The easiest way to install MongoDB on Mac is through [Homebrew](brew.sh). If you want to install it manually, MongoDB provides instructions [here](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-os-x).

1. If you don't have Homebrew installed, open a terminal window and run ```ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"```
2. In the terminal, run ```brew install mongodb```

### Install the PencilBlue command-line interface tool
1. In the terminal, run ```sudo npm install -g pencilblue-cli``` and enter your password when prompted.

### Install and Run PencilBlue
1. Once pencilblue-cli is installed, in the terminal, cd to the directory that you want the PencilBlue directory to install to.
2. Run ```pencilblue install [directory]``` where directory is the name of the folder you want PencilBlue to be installed to. Follow the instructions.
3. cd to the directory you installed PencilBlue to and run ```pencilblue start```
4. You should now be able to navigate to your install of PencilBlue through the URL you specified in the install.

# ![](http://i.imgur.com/U1ZbThg.png?1) Linux Installation