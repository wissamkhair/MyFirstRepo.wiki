
## 3- Install Windows Subsystem for Linux ([WSL2](https://docs.microsoft.com/en-us/windows/wsl/install-win10#install-windows-subsystem-for-linux))
1. You must first enable the "Windows Subsystem for Linux" optional feature before installing any Linux distributions on Windows.
Open PowerShell as Administrator and run:
````PowerShell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
````
and restart your machine.

2. Update to WSL2, and to update to WSL 2, you must be running Windows 10.
- Requirements
  * For x64 systems: Version 1903 or higher, with Build 18362 or higher.
  * For ARM64 systems: Version 2004 or higher, with Build 19041 or higher.
  * Builds lower than 18362 do not support WSL 2. Use the Windows Update Assistant to update your version of Windows.

3. Enable Virtual Machine feature,  open PowerShell as Administrator and run:
````PowerShell
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
````
Restart your machine to complete the WSL install and update to WSL 2.

4. Download and install the [Linux kernel update package](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)

5.  Set WSL 2 as your default version, open PowerShell and run this command to set WSL 2 as the default version when installing a new Linux distribution:

````PowerShell
wsl --set-default-version 2
````
6. Install your Linux distribution of choice, open the Microsoft Store and select your favorite Linux distribution.
<img src="https://docs.microsoft.com/en-us/windows/wsl/media/store.png" width="500">

The following links will open the Microsoft store page for Ubuntus distribution:
* [Ubuntu 16.04 LTS](https://www.microsoft.com/store/apps/9pjn388hp8c9)
* [Ubuntu 18.04 LTS](https://www.microsoft.com/store/apps/9N9TNGVNDL3Q)
* [Ubuntu 20.04 LTS](https://www.microsoft.com/store/apps/9n6svws3rx71)

## 4- Install [Docker Desktop](https://docs.docker.com/docker-for-windows/install/)
Docker Desktop for Windows is the Community version of Docker for Microsoft Windows. You can download Docker Desktop for Windows from [Docker Hub](https://hub.docker.com/editions/community/docker-ce-desktop-windows/).

1. Double-click Docker Desktop Installer.exe to run the installer.
2. When prompted, ensure the Enable Hyper-V Windows Features option is selected on the Configuration page.
3. Follow the instructions on the installation wizard to authorize the installer and proceed with the install.
4. When the installation is successful, click Close to complete the installation process.
5.If your admin account is different to your user account, you must add the user to the docker-users group. Run Computer Management as an administrator and navigate to  Local Users and Groups > Groups > docker-users. Right-click to add the user to the group. Log out and log back in for the changes to take effect.
6. Open Docker Desktop Setting page and make sure to use WSL2 engine
<img src="https://user-images.githubusercontent.com/57110154/97089301-79f85280-163f-11eb-962b-80950293442f.jpg" width="500">

7. make sure to choose which distro you want to integrate with
<img src="https://user-images.githubusercontent.com/57110154/97089298-795fbc00-163f-11eb-9001-8efef57d7c1e.jpg" width="500">