**NOTE**: This project requires [Python](https://www.python.org/downloads/) 3.7+ to run.

1. Go to the Python page (https://www.python.org/downloads/) and download, then, install Python version 3. **Make sure that the checkbox is checked for Python to be added to the PATH**

    A more detailed and in-depth guide on how to install Python for your system OS can be found [here](https://realpython.com/installing-python/)
    
2. **[Optional]** Open a new `bash terminal` and create and activate a new virtual environment in the project directory:
    ```bash
    mkdir project_directory

    cd /path/to/project

    python -m venv /path/to/new/virtual/environment
   
    source venv/bin/activate
    ```
   
    ![Screenshot](https://raw.githubusercontent.com/FirstStreet/fsf_api_access_python/master/doc/images//mac_2.1.png)
    
3. Use pip to install the project. For a successful install, look for `Successfully installed ... fsf-api-access-python-x.x.x...` 
    ```sh
    cd /path/to/project
   
    pip install fsf-api-access-python
    ```

    **NOTE:** there appears to be an issue installing the `shapely` library used for the geometry representation in OSX and Python 3.9. A temporary solution is to first run [this solution](https://github.com/Toblerity/Shapely/issues/1040):

    ```bash
    brew install geos
    ``` 
    
    (Thanks to @Steve-Koller for identifying the problem and solution!)

    ![Screenshot](https://raw.githubusercontent.com/FirstStreet/fsf_api_access_python/master/doc/images//mac_2.2.png)
    
    ![Screenshot](https://raw.githubusercontent.com/FirstStreet/fsf_api_access_python/master/doc/images//mac_2.3.png)
  
7. The project is now setup and can be ran through one of the two methods. See the `Products` tab for additional details on the flood data products provided by the First Street Foundation API.
    ```sh
    Example Final File Structure:
    
    .
    ├── venv
    ├── my_script.py