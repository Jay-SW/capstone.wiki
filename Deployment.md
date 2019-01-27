## Heroku
The project is currently setup to deploy to [Heroku](https://www.heroku.com/).

The steps to deploy to Heroku are as follows:

**From the commandline**
1. Login to Heroku
```
> heroku login
```

2a. Create a new Heroku application if one does not yet exist
```
> heroku create
```

2b. If deploying to an existing application, specify the application to deploy to 
```
> heroku git:remote -a {HEROKU APPLICATION NAME}
```

3. Initialize git and commit the changes
```
> git init
> git add .
> git commit -m "Your Commit Message"
```

4. Push to Heroku
```
> git push heroku master
```


## Other
If you are planning on deploying the application somewhere other than Heroku, the following lines can be removed from the project **settings.py** file:
```
import django_heroku
django_heroku.settings(locals())
```