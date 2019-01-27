## Emailing
The following block should be configured in the project **settings.py** file:
```
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'

#Currently setup to use Gmail but can be changed to your email host of choice
EMAIL_HOST = 'smtp.gmail.com' 
EMAIL_PORT = 587
EMAIL_USE_TLS = True

# Private login information should be stored in an environment variable: os.environ.get('{VARIABLE NAME}')
EMAIL_HOST_USER = ''
EMAIL_HOST_PASSWORD = ''
```

## Google Maps API
TBA

## Yelp API
TBA

## Facebook API
TBA

## Twitter API
TBA