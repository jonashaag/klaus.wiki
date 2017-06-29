Contributed by Alex Marandon ([@amarandon](https://github.com/amarandon))

To deploy klaus with mod_wsgi, you'll need to create a small Python script exposing a WSGI `application`. You'll also need to configure Apache so that it uses your script.

You may use the example script shipped with klaus, `klaus.contrib.wsgi`.

### Smart HTTP support
The smarthttp function requires a small change to the apache configuration to properly work. This is due to the fact that mod_wsgi will not send the authentication data to the application to prevent security issues ([see wsgi faq](https://code.google.com/p/modwsgi/wiki/FrequentlyAskedQuestions#Access_Control_Mechanisms)). The can be resolved by adding `WSGIPassAuthorization On` to your virtual host configuration.

See also https://github.com/jonashaag/klaus/issues/102

Then see [Smart HTTP](https://github.com/jonashaag/klaus/wiki/Smart-HTTP) for general instructions for enabling Smart HTTP.

### Contrib scripts

To use the wsgi_autoreload from contrib, use this wrapper script with the embedded config:
```py
import os

config = {
    "KLAUS_SITE_NAME": "klaus on BMG LABTECH git server",
    "KLAUS_REPOS_ROOT": "/srv/git/",
    "KLAUS_CTAGS_POLICY": "tags-and-branches",
    #"KLAUS_HTDIGEST_FILE": "",
    #"KLAUS_USE_SMARTHTTP": "",
    #"KLAUS_REQUIRE_BROWSER_AUTH": "",
    #"KLAUS_DISABLE_PUSH": "",
    #"KLAUS_UNAUTHENTICATED_PUSH": "",
}

for k,v in config.iteritems():
    os.environ[k] = v

from klaus.contrib.wsgi_autoreload import application
```

### Custom script

Here is a custom sample WSGI script:
```py
# -*- coding: UTF-8 -*-
# wsgi.py

# Optional: if you install klaus in a virtualenv, you need to tell Python 
# about your environment's site-packages directory
import site
site.addsitedir('/path/to/env/lib/python2.7/site-packages')


# Your klaus site title. Make sure it's a unicode object if it 
# contains non-ascii characters
TITLE = u"My site title"

# A list of paths pointing to your git repositories
REPOSITORIES = [
    "/path/to/repo1.git",
    "/path/to/repo2.git",
]

# klaus provides a make_app function that creates a WSGI application
from klaus import make_app

# Create the application
application = make_app(REPOSITORIES, TITLE)
```

And here is a sample Apache virtual host configuration:
```
<VirtualHost *:80>
    ServerAdmin admin@example.com
    ServerName git.example.com

    WSGIScriptAlias / /path/to/wsgi.py  # This should point to your WSGI script
    WSGIDaemonProcess git.example.com user=www-data processes=2 threads=4 display-name=%{GROUP}
    WSGIProcessGroup git.example.com

</VirtualHost>
```

To enable Smart HTTP, you need to modifiy your WSGI script a little bit:
```python
...
HTDIGEST = open("/path/to/klaus-users")
application = make_app(
        REPOS, TITLE,
        True, HTDIGEST
)
...
```
If the htdigest parameter is not provided pushing will be disabled.