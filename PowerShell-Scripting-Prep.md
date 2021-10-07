## Visual studio setting

* Installing visual studio code on Xubuntu-wan

```
sudo snap install --classic code
```

* Integrate visual studio code with your github repo

   Once in visual studios use the walkthrough and select desired options. Sync account to GitHub and allow git to have perms. Go into source control and clone 480 github.

* Install powershell extension for code

This can be done using the search extensions feature in visual studio.

## Script Goals

* Script Library
* PowerShell script that prompts a user for all parameters required to create a linked clone with the following variables 
   * your vcenter hostname or ip
   * the base vm name (what you want to clone)
   * the destination vm name
   * linked or full clone
        * Note, a full clone should be made from the "Base Snapshot" 
   * The esxi server on which this clone is to run
   * the datastore where the clone should be stored
   * You should fail gracefully and let the user know if any parameters are in error.
   * Optional
        * Read default parameter values from a file
        * Set the new vm's network adapters to a network of your choice.
        * Power the vm on