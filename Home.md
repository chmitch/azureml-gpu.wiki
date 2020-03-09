# Setup

## Part 1 - Create an Azure Machine Learning Workspace
1. Login to the Azure Portal.
1. On the home screeen create a new resource<img src="./images/01.png"/>
1. Select "AI + Machine Learning" and "Machine Learning" for the resource type.<img src="./images/02.png"/>
1. Choose a workspace name, resource group name, and location.  Be sure to check "Enterprise" for the workspace edition.<img src="./images/03.png"/>
1. Select "Review and Create".
1. Select "Create".
1. Once your environment is done being created you can select "Go to resource". <img src="./images/04.png"/>
1. Finally select "Launch now" to enter the Azure Machine Learning workspace.

## Part 2 - Create a Compute Instance

Compute Instances provide a managed environment for Jupyter notebooks.  These preconfigured VMs provide a simple way to write code that is stored in storage that is part of your workspace.  To create a compute instance.

1. Navigate to the compute section. <img src="./images/05.png"/>
1. Select "New" <img src="./images/06.png"/>
1. Enter a compute name and VM size.<img src="./images/07.png"/>
1. Note:  At this point in time you'll need to decide how you need SSH access to the VM.  There is a fairly comprehensive guide to creating ssh keys and connecting to vms with ssh <a href="https://docs.microsoft.com/en-us/azure/virtual-machines/linux/ssh-from-windows">here</a>.
1. Click "Create".

## Part 3 - load the code

### Option 1 - Load manually via Azure Machine Learning Studio
1. Clone the repo locally either by using "git clone" or downlaoding the repo as a zip.
1. Navigate to the "Notebooks" section.<br/><img src="./images/08.png"/>
1. On the toolbar you'll have several options for interacting with files.  Select the icon to upload a folder.<img src="./images/09.png"/> 
1. Navigate to and select the folder you'd like to upload.
1. When prompted, select "Upload".<img src="./images/10.png"/>
Note:  This method may cause you to upload a .git directory that is unnecessary.
1. In the end you should end up with a directory like:<img src="./images/11.png">

### Option 2 - Load via git and ssh

1. Open an ssh connection to your compute instance.
1. Each compute instance is precreated with a mount to external notebook storage.  This will be visible in the ssh session under the "cloudfiles" directory.
1. Navigate to the bottom of the code files directory structure, which should be cloudfiles/code/users/{username}
1. Execute a git clone for the repo.
1. Back in the Azure Machine Learning Studio, navigate to Notebooks.<img src="./images/08.png"/>
1. You should end up with a directory like:<img src="./images/11.png">
