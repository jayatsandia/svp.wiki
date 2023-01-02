
# Graphical User Interface (GUI)

The Graphical User Interface can be launched with `python ui.py`, or, if using Poetry, `poetry run python ui.py`. This software will read the directory structure of all the imported working directories to populate the left pane of the GUI environment. Manipulating the tests/suites in the GUI will all be reflected in the subdirectories of the associated working directory. 

![](img/svp_screenshot.PNG)

### Working Directories 

To add a working directory use `File` -> `Add SVP Directory...` and navigate to level that shows "Lib", "Scripts", "Tests", "Suites", and/or "Results" subdirectories. 

![](img/import_working_directory.PNG)

During the import, the SVP will scan the subdirectories to populate the "Scripts", "Tests", "Suites", and/or "Results" information in the left pane.  

If you have a problem with the import, you may get error information in the GUI, the python panel, or in `$HOME/.sunspec/sunssvp_script.log`.

### Creating Tests/Suites

Right click on test/suite --> `New` --> `Test...`/`Suite...`.  You can also create directories to organize tests and suites. This information will be reflected in the file structure on the hard disk.  

### Configuring Tests/Suites

Right click -> `edit` -> modify the parameters. 

Note: if you find you are getting errors, it's possible that the default value for this parameter is setting the field to a int, float, str, or some other value that you're not using. 

![](img/edit_parameters.PNG)

### Run Tests/Suites

Right click on the test/suite (or in the right pane with it displayed) and `run`. 

### Results

Drill through the results in the left.  You can open `.txt`, `.csv`, and `.xlsx` files by double clicking on them. 

### Live Code Changes

It's common to change driver and script code with the SVP open.  In cases where the drivers, abstraction layers, or links to these are changed in the script, you will either have to restart the program or right click -> `rescan` the high level directory.  Modifying the underlaying  `.tst` test or `.ste` suite files will require a `rescan`. 