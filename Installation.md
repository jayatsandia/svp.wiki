
# SVP Installation 

In an attempt to make this easier for everyone to use, the team have created several options for installing the software: 
* Manual 
* Bash/batch scripts
* Poetry
* Docker

### Python dependency issue

```diff
- Warning! The SVP's use of wxPython for the GUI has delicate dependency issues. 
- Please only use the tested versions of Python 3.8.0 through 3.9.14 or you will be sorry...
- Windows Python installers are at https://www.python.org/downloads/windows/. 
```

It is recommended that you use Python 3.9.12 or 3.9.14 to run the SVP. For convenience, here's a [64-bit Python 3.9.13 Windows Installer](https://www.python.org/ftp/python/3.9.13/python-3.9.13-amd64.exe).

### Manual

1. Install Python 3.9.X on your computer.
2. Download/clone the OpenSVP code [here](https://github.com/jayatsandia/svp)
3. Install missing packages: `pip install -r svp_requirements.txt`
4. Get the SVP equipment drivers from [here](https://github.com/jayatsandia/svp_energy_lab)
5. Download/clone additional working directories needed for your use case. These include scripts, tests, and suites for these applications.  
    * [IEEE 1547.1-2020](https://github.com/jayatsandia/svp_1547.1)
    * [UL 1741 SA](https://github.com/jayatsandia/svp_UL1741SA)
    * [Additional SVP Tools](https://github.com/jayatsandia/svp_additional_tools)
6. Add the SVP equipment drivers to each of the additional working directories so they can interact with equipment. 
   * Copy the contents from `svp_energy_lab/Lib` to `<working directory>/Lib` for each of the working directories.  
   * In some cases, there will be other files in `<working directory>/Lib`, so be careful to not remove these files. 
7. Run the software: `python ui.py`

### Bash/Batch Script
In an attempt to automate the process in the manual steps above, you may install the SVP using the following: 

1. Install Python 3.9.12
2. Install Git
3. Run the script: 
    * On Windows machines, start PowerShell as an Administrator: 
        ```
        PS > git clone https://github.com/jayatsandia/svp.git
        PS > cd .\svp\
        PS > .\svp_install.ps1
        ```
    NOTE: Many Windows machines will not permit `.ps1` scripts from running, so you may be better off starting a MINGW64 shell (that comes with git) and following the steps for Unix, below. 
    * On Unix machines:
        ```
        $ git clone https://github.com/jayatsandia/svp.git
        $ cd svp/
        $ sudo ./install_svp.sh
        ```

### Poetry
[Poetry](https://python-poetry.org/) is a Python dependency management tool.  It will create an local python environment with all the dependencies in order to run the code without affecting other local python applications. 

1. Install Python 3.8.0-3.9.12. 
2. Install poetry: `pip install poetry`
3. Clone the repo: `git clone https://github.com/jayatsandia/svp.git`
4. Install dependencies and run: 
    ```
    cd svp
    poetry install
    poetry run python ui.py
    ```
5. Get the SVP equipment drivers from [here](https://github.com/jayatsandia/svp_energy_lab)
6. Download/clone additional working directories needed for your use case. These include scripts, tests, and suites for these applications.  
    * [IEEE 1547.1-2020](https://github.com/jayatsandia/svp_1547.1)
    * [UL 1741 SA](https://github.com/jayatsandia/svp_UL1741SA)
    * [Additional SVP Tools](https://github.com/jayatsandia/svp_additional_tools)
7. Add the SVP equipment drivers to each of the additional working directories so they can interact with equipment. 
   * Copy the contents from `svp_energy_lab/Lib` to `<working directory>/Lib` for each of the working directories.  
   * In some cases, there will be other files in `<working directory>/Lib`, so be careful to not remove these files. 

### Docker (not currently working)

There's currently an issue with using the python docker images to build a working version of wxPython.  If someone would like to find another docker image that doesn't have this issue, that would be great. 

```
git clone https://github.com/jayatsandia/svp.git
cd svp
sudo docker build -t svp .
```

## Troubleshooting
* When running tests/suites from the IEEE 1547 working directory, if `p1547` fails to import correctly from `svpelab`, verify the operating system language is set to English.  There have been problems when the OS is set to Spanish or French. 
