###DM Requires:
* A *nix like environment (e.g., Linux, MacOS X, etc.). Use Windows at your own risk.
* Python 2.7. If your linux build does not come with Python 2.7, you may need to compile it using a prefix and alt install. The required python libraries are specified in requirements.txt, and can be installed with `pip install -r requirements.txt`.
* A Database of your choosing. Postgres was used during DM's development, so it is known to work well with DM. [MySQL has some known tedious but solvable issues](https://github.com/timandres/DM/wiki/Using-the-DM-Backend-with-MySQL)
* [4store](http://4store.org) for RDF Storage
* A python WSGI server of your choice to run the Django instance. We use [Gunicorn](http://gunicorn.org), but it's not required. An advantage of this approach over Apache's mod_wsgi is that you can easily use [virtual environments](http://virtualenv.org).
* A Web Server, like Apache or NginX. You'll need this to serve static files, as well as to proxy to your Python server.
* A search engine backend [compatible with Django-Haystack](http://django-haystack.readthedocs.org/en/latest/backend_support.html). We use [Apache Solr 3.5.0](http://archive.apache.org/dist/lucene/solr/3.5.0/).

4store initial setup
```
4s-backend-setup <db name>
```

Running 4store
```
4s-backend <db name>
4s-httpd -p 8000 <db name>
```

[Configuring Apache Solr for DM](http://django-haystack.readthedocs.org/en/latest/installing_search_engines.html#solr)
In settings_local.py
```
HAYSTACK_CONNECTIONS = {
    'default': {
        'ENGINE': 'haystack.backends.solr_backend.SolrEngine',
        'URL': 'http://127.0.0.1:8983/solr'
        # ...or for multicore...
        # 'URL': 'http://127.0.0.1:8983/solr/mysite',
    },
}
```

With this baseline software installed, you can clone the Git repository into whatever location suits you on your server. You'll need to navigate to workspace/static/js/ and run the checkout_closure_library shell script, which clones the Google Closure Javascript library into its proper location. I'd recommend also setting up a virtualenv for DM, which will ensure that you've always got the proper version of Python and its libraries for use with it.

DM's core Django settings are set up in settings.py, but you can modify more commonly changed settings in the settings_local.py file which the settings.py file will always import. You can copy settings_local_template.py as a starting point. Most of the settings are [standard Django settings](https://docs.djangoproject.com/en/1.5/ref/settings/), with the exception of FOUR_STORE_URIS, which points to the querying and update URLs of the 4store instance set up for DM. In your settings_local file, you should set STATIC_ROOT and STATIC_URL to the appropriate locations to store static files for serving on your machine. Also be sure to [set HAYSTACK_SETTINGS to point to your search engine instance](http://django-haystack.readthedocs.org/en/latest/tutorial.html#configuration). You may also change the STORE_HOST setting to set the base URI used to mint new URIs generated for RDF data by the system.

As with any Django project, after you've changed the appropriate settings, you should run `manage.py collect static` to place the static files in the appropriate directory to be served, and `manage.py syncdb` to create tables in the database. Because the semantic_store Django app in DM is managed using South for database migrations, you'll also need to run `manage.py migrate` after the syncdb step. If you're using MySQL, [you'll need to take some additional steps before performing the initial migration](https://github.com/timandres/DM/wiki/Using-the-DM-Backend-with-MySQL) to avoid problems with long indexes.

To run a dynamic server hosting DM, you'll need to use a Python WSGI server like Gunicorn or WSGI. Documentation on running a Gunicorn server can be found [here](http://docs.gunicorn.org/en/latest/install.html). While Gunicorn's developers highly recommend that you use Nginx as its proxy server, you can also use Apache with configuration along these lines:
```
ProxyPreserveHost On
AllowEncodedSlashes NoDecode
<Location "/dm/">
    ProxyPass http://127.0.0.1:8000/dm/
    ProxyPassReverse http://127.0.0.1:8000/dm/
    RequestHeader set SCRIPT_NAME /dm
</Location>
```
You'll also need to configure Nginx or Apache to serve DM's static files from the directory you specified in settings_local.py at the URL you specified in the same file.