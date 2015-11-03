If you have Apache as a reverse proxy in front of the actual Klaus instance, the easiest way to set it up is to run it as a wsgi application and use the ProxyFix() class from werkzeug.

Add the following to the end of your WSGI wrapper to make it pick up the canonical location properties from the environment:

    from werkzeug.contrib.fixers import ProxyFix
    application = ProxyFix(application.wsgi_app)

In addition, the proxy server will need to pass the canonical location properties through to the application.  Set X-Forwarded-For and X-Script-Name for ProxyFix to work. If you e.g. have the following section in your Apache configuration:

    <Location /code>
       ProxyPass http://klaus.example.com/
    </Location>

Change it to the following to make klaus pick up the correct Canonical URL:

    <Location /code>
       ProxyPass http://klaus.example.com/
       ProxyPassReverse http://code.publichost.com/
       RequestHeader set X-Script-Name /code
    </Location>