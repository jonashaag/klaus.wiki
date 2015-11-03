If you have a reverse proxy in front of the actual klaus instance, the easiest way to set it up is to run it as a WSGI application and use [werkzeug's `ProxyFix` class](http://werkzeug.pocoo.org/docs/latest/contrib/fixers/).

Add the following to the end of your WSGI wrapper to make it pick up the canonical location properties from the environment:

```py
from werkzeug.contrib.fixers import ProxyFix
application = ProxyFix(application.wsgi_app)
```

In addition, the proxy server will need to pass the canonical location properties through to the application.  Set *X-Forwarded-For* and *X-Script-Name* for `ProxyFix` to work.  If the proxy functions as a SSL/TLS termination proxy (i.e. HTTPS is provided between the browser and reverse proxy but HTTP is used between the reverse proxy and klaus), you'll have to add the *X-Scheme* header as well.

## Apache example
If you e.g. have the following section in your Apache configuration:

```apacheconf
<Location /code>
   ProxyPass http://klaus.example.com/
</Location>
```

Change it to the following to make klaus pick up the correct Canonical URL:

```apacheconf
<Location /code>
   ProxyPass http://klaus.example.com/
   ProxyPassReverse http://code.publichost.com/
   RequestHeader set X-Script-Name /code
</Location>
```

For the TLS/SSL termination proxy setup, add the *X-Scheme* header:

```apacheconf
<Location /code>
   …
   RequestHeader set X-Scheme https
</Location>
```