1. Install Python. 
The Internet Readiness Utility was developed on **Python Version 3.7.0**

***

2a. (Recommended) Install virtualenv which is used to create virtual environments.
```
> pip install virtualenv
```

***

2b. (Recommended) Create a new virtual environment.
```
> virtualenv {YOUR ENVIRONMENT NAME}
```

***

2c. (Recommended) Activate your newly created virtual environment using the activate.bat file in the Scripts folder
```
> source {YOUR ENVIRONMENT NAME}/scripts/activate
```

***

2d. To deactivate the virtual environment later:
```
> deactivate
```

***

3. From the project root, install the dependencies from the requirements.txt file
```
> pip install -r requirements.txt
```

***

4. Configure the **settings.py** file of the project.
See the [Configuration Section](https://github.com/Jay-SW/capstone/wiki/Configuration).