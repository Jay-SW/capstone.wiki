The following settings will need to be updated in the **settings.py** file of the project.

**NOTE:** Private login information and other sensitive details should be stored in an environment variable instead of explicitly typed.
```
EXAMPLE_SETTING = os.environ.get('{VARIABLE NAME}')
```
***

## Emailing
```
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'

#Currently setup to use Gmail but can be changed to your email host of choice
EMAIL_HOST = 'smtp.gmail.com' 
EMAIL_PORT = 587
EMAIL_USE_TLS = True

EMAIL_HOST_USER = ''
EMAIL_HOST_PASSWORD = ''
```

## Google Maps API
```
GOOGLE_MAPS_KEY = ''
```

## Yelp API
```
YELP_KEY = ''
```

## Facebook API
```
FACEBOOK_APP_ID = ''
FACEBOOK_SECRET = ''
FACEBOOK_PAGE_ID = ''
FACEBOOK_ACCOUNT_NAME = ''
FACEBOOK_ACCESS_TOKEN = ''
```

## Twitter API
```
TWITTER_CONSUMER_KEY = ''
TWITTER_CONSUMER_SECRET = ''
TWITTER_ACCESS_TOKEN = ''
TWITTER_ACCESS_SECRET = ''
```

## NMAP
```
# Enable/Disable NMap Port Scanning from the website
NMAP_ENABLED = True/False

# The NMap command to be executed - Can be configured by adding/removing command-line parameters
NMAP_COMMAND = 'nmap'
```

## MISC
```
# Should be set to False on the Production version
DEBUG = True/False 

# Should be configured to allow your Host
ALLOWED_HOSTS = ['*']

# Set to True to force HTTP to redirect to HTTPS
SECURE_SSL_REDIRECT = True/False
```

## Database
```
# Configure to your database of choice
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}
```