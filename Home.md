# GoSync
GoSync is an open source Google Drive client for Linux written in python.

It synchronizes all your files between your local drive and your Google Drive except for Google Documents.
 Changes to your local drive are immediately uploaded to your Google Drive.

GoSync checks every 10 minutes for any changes to your Google Drive to update your local drive.

## Installation or Upgrade GoSync 

---

### YouTube Video - Howto Install GoSync
 
This YouTube video show all the steps to have GoSync working on Python 2.7 (Ubuntu 18.04) : https://youtu.be/8hcwhnHre7s

---

To install GoSync, follow below steps.

*If you upgrade, go directly to the last section "Install or Upgrade GoSync from the sources".*

### New Installation
1. Install the prerequisites 

   For **Python 2.7** (ubuntu 18.04)
      Open a console then:
      * Install Python :
        ```bash
        sudo apt-get install python
        ```
      * Install wxPython :
        ```bash
        sudo apt-get install python-wxgtk3.0
        ```
      * Install Package Installer for Python (pip) :
        ```bash
        sudo apt-get install python-pip
        ```

   For **Python 3** (ubuntu 20.04)
      Open a console then:
      * Install Python :
        ```bash
        sudo apt-get install python3 (must already be installed)
        ```
      * Install wxPython :
        ```bash
        sudo apt-get install python3-wxgtk4.0
        ```
      * Install Package Installer for Python (pip) :
        ```bash
        sudo apt-get install python3-pip
        ```

1. Retrieve the file "Crendentials.json" (Enable Google Drive API)
   * Goto to the Google Drive API (https://developers.google.com/drive/api/v3/quickstart/python)
   * In the section “*Step 1: Turn on the Drive API*” : Click on the button “**Enable the Drive API**”.
   * In the window “*Configure you OAuth client*” : keep selection “__Desktop app__” then click on “**Create**”
   * In the window “*You're all set!*” : click on “**Download Client Configuration**”
   * Save the file “__Credentials.json__” to a location of your choise.

1. Retrieve the file "Crendentials.json" (Enable Google Drive API)
   * Goto to the Google Drive API (https://developers.google.com/drive/api/v3/quickstart/python)
   * In the section “*Step 1: Turn on the Drive API*” : Click on the button “**Enable the Drive API**”.
   * In the window “*Configure you OAuth client*” : keep selection “__Desktop app__” then click on “**Create**”
   * In the window “*You're all set!*” : click on “**Download Client Configuration**”
   * Save the file “__Credentials.json__” to a location of your choise.

1. Install or Upgrade GoSync from the sources
   * Go to (https://github.com/hschauhan/gosync)
   * Download the zip file
   * Extract to the directory of your choice (ex : Donwload) : You should have a new directory called “gosync-0.4”.

     Open a console to type below commands (extract directory used is “Downloads”): 
   * go to the “gosync-0.4” directory
     ```bash
     cd ~/Downloads/gosync-0.4
     ```
   * Install GoSync

     For **Python 2.7** (ubuntu 18.04)
     ```bash
     sudo pip install --upgrade .
     ```

     For **Python 3** (ubuntu 20.04)
     ```bash
     sudo pip3 install --upgrade .
     ```
   * (Optional) you can remove the directory you just downloaded
     ```bash
     rm -r ~/Downloads/gosync-0.4
     ```

   * Start GoSync, from the console, simply type:  
     ```bash
     GoSync
     ```
