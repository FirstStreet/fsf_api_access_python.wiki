1. Create a new Python script (by using notepad or any other text editor) and initialize a First Street Foundation API Client. 

    **[Reminder] Keep your API key safe, and do not share it with others!**

    [NOTE] This method will **NOT** generate a CSV by default. An argument must be passed to generate a CSV.

    ```python
    # Contents of my_script.py
    import firststreet
    fs = firststreet.FirstStreet("api-key")
    ```
    
    <a name="client-init"></a>
    #### [Client Initialization Details](#toc)
    
    ```python
    firststreet.FirstStreet(api_key, [connection_limit], [rate_limit], [rate_period], [version], [log])
    ```
    
    <a name="client-arguments"></a>
    #### [Arguments](#toc)
    * api_key `string`: The assigned API key to access the API.
    * connection_limit `int=100`: The max number of connections to make
    * rate_limit `int=20000`: The max number of requests during the period
    * rate_period `int=1`: The period of time for the limit
    * version `string= v1`: The version of the API to access. Defaults to the current version.
    * log `bool= True`: Setting for whether to log info or not. Defaults to True.

2. Call one of the methods described below in the `Products` section with the required arguments. See the `Examples` section for more examples.
    ```python
    fs.<product>.<product_subtype>(<search_items: list>, <lookup_type: string>, <csv: boolean>)
    ```
    
    ![Screenshot](https://raw.githubusercontent.com/FirstStreet/fsf_api_access_python/master/doc/images//2.2.1.png)
    
    OR
    
    ![Screenshot](https://raw.githubusercontent.com/FirstStreet/fsf_api_access_python/master/doc/images//2.2.2.png)
    
    ![Screenshot](https://raw.githubusercontent.com/FirstStreet/fsf_api_access_python/master/doc/images//2.2.3.png)
    
3. Run the python script.

    ![Screenshot](https://raw.githubusercontent.com/FirstStreet/fsf_api_access_python/master/doc/images//2.3.1.png)


<a name="jupyter_setup"></a>
### [If you are using Jupyter Notebook](#toc)
1. Add the following to the top of the file before the [client initialization](client-init) to allow the jupyter notebook and download loops to work correctly

    ```python
    # Setup For Notebook only
    import nest_asyncio
    nest_asyncio.apply()
    ```