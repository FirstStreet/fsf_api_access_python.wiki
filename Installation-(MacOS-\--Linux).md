**(Image updates in progress)**

**NOTE**: This project requires [Python](https://www.python.org/downloads/) 3.7+ to run.

1. Go to the Python page (https://www.python.org/downloads/) and download, then, install Python version 3. **Make sure that the checkbox is checked for Python to be added to the PATH**

    A more detailed and in-depth guide on how to install Python for your system OS can be found [here](https://realpython.com/installing-python/)
    
2. **[Optional]** Open a new `bash terminal` and create and activate a new virtual environment in the project directory:
    ```bash
    python -m venv /path/to/new/virtual/environment
   
    cd /path/to/project
   
    source venv/bin/activate
    ```
    
    ![Screenshot](https://raw.githubusercontent.com/FirstStreet/fsf_api_access_python/master/doc/images//1.4.1.png)
    
    ![Screenshot](https://raw.githubusercontent.com/FirstStreet/fsf_api_access_python/master/doc/images//1.4.2.png)
    
3. Use pip to install the project
    ```sh
    cd /path/to/project
   
    pip install fsf-api-access-python
    ```
    
    ![Screenshot](https://raw.githubusercontent.com/FirstStreet/fsf_api_access_python/master/doc/images//1.5.2.png)
    
    ![Screenshot](https://raw.githubusercontent.com/FirstStreet/fsf_api_access_python/master/doc/images//1.5.1.png)
    
7. The project is now setup and can be ran through one of the two methods. See the `Products` tab for additional details on the flood data products provided by the First Street Foundation API.
    ```sh
    Example Final File Structure:
    
    .
    ├── venv
    ├── my_script.py