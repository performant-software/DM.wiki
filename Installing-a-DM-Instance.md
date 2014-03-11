DM Requires:
* A *nix environment (e.g., Linux, MacOS X, etc.). Use Windows at your own risk.
* Python 2.7. If your linux build does not come with Python 2.7, you may need to compile it using a prefix and alt install. The required python libraries are specified in requirements.txt, and can be installed with `pip install -r requirements.txt`.
* A Database of your choosing. Postgres was used during DM's development, so it is known to work well with DM. [MySQL has some known tedious but solvable issues](https://github.com/timandres/DM/wiki/Using-the-DM-Backend-with-MySQL)
* [4store](http://4store.org) for RDF Storage
* A python WSGI server of your choice to run the Django instance. We use [Gunicorn](http://gunicorn.org), but it's not required. An advantage of this approach over Apache's mod_wsgi is that you can easily use [virtual environments](http://virtualenv.org).
* A Web Server, like Apache or NginX. You'll need this to serve static files, as well as to proxy to your Python server.
* A search engine backend [compatible with Django-Haystack](http://django-haystack.readthedocs.org/en/latest/backend_support.html). We use [Apache Solr 3.5.0](https://lucene.apache.org/solr/).