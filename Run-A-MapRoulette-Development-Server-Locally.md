This guide walks you through manually setting up MapRoulette on your local machine for development. If you want to deploy a server for testing or production, please see the [deployment documentation](https://github.com/osmlab/maproulette/wiki/Maproulette-Instance-Quickstart-Guide)

## Dependencies

First we need to set up system level dependencies. This is different for Linux and OSX.

### Linux

On a fresh Ubuntu 12.04 LTS (also successfully tested on 13.04 and 13.10):

    sudo apt-get install software-properties-common python-software-properties postgresql-server-dev-all python-dev git virtualenvwrapper postgresql-client

Also make sure you have Postgis 2.0+. Ubuntu does not offer Postgis 2.0+ yet as part of their packages, see [here](http://trac.osgeo.org/postgis/wiki/UsersWikiInstall) for guidance. In short:

    sudo apt-get install autoconf libtool libxml2-dev libgeos-dev libproj-dev libgdal-dev
    wget http://download.osgeo.org/postgis/source/postgis-2.x.x.tar.gz
    tar zxvf postgis-2.x.x.tar.gz
    cd postgis-2.x.x
    ./autogen.sh
    ./configure
    make && make install

The above tested on Ubuntu 13.10 only. 

If you want to install the latest PostgreSQL and PostGIS from packages for a non-LTS version of Ubuntu, [this](http://askubuntu.com/a/289388/23679) may help.

### OSX

[See installation with Homebrew](https://gist.github.com/mvexel/5526126)

For PostgreSQL, rely on [Postgres.app](http://postgresapp.com/) - it contains recent versions of PostgreSQL and PostGIS and just works.

For easy access to the PostgreSQL related command line tools, add the following to your shell startup:

    PATH=/Applications/Postgres93.app/Contents/MacOS/bin:${PATH}

### Setting up the database

Next we need to make sure we have our MapRoulette database instance set up. MapRoulette uses PostgreSQL through the  [http://www.sqlalchemy.org](SQLAlchemy) ORM and the [https://geoalchemy-2.readthedocs.org/en/latest/](GeoAlchemy2) spatial ORM. Unfortunately, GeoAlchemy2 only supports PostgreSQL / PostGIS, so we need to rely on that.

As the `postgres` user:

    createuser -s -P osm

Enter the password `osm` twice. On Mac, you can skip this step, as you will connect to the PostgreSQL database using your system account.

Now create the three databases for the production, test and dev environments:

    createdb -O osm maproulette
    createdb -O osm maproulette_test
    createdb -O osm maproulette_dev

Again, on Mac, you don't need to specify ownership. Leave out the `-O osm`.

Now you can switch back to a non-postgres user.

Add PostGIS extensions to the databases:

    psql -h localhost -U osm -d maproulette -c 'CREATE EXTENSION postgis'
    psql -h localhost -U osm -d maproulette_test -c 'CREATE EXTENSION postgis'
    psql -h localhost -U osm -d maproulette_dev -c 'CREATE EXTENSION postgis'

### Setting up your environment

If you have not used `virtualenvwrapper` before, you should spawn a new shell at this point for the `virtualenvwrapper` scripts to be sourced.

Set up the virtual environment and activate it:

    mkvirtualenv maproulette

### Setting up MapRoulette itself

#### Clone the repo

    git clone https://github.com/osmlab/maproulette.git

#### Install the python requirements

    cd maproulette/
    pip install -r requirements.txt

Wait for things to be downloaded, compiled and moved into place. There will be warnings, but the process should end with a confirmation that a bunch of python modules were installed.

#### Add MapRoulette to the Virtual Environment
Ensure that the maproulette namespace will be accessible to the virtualenv:

    add2virtualenv .

#### Configuration files
Have a look at the configuration defaults at `maproulette/config/__init__.py` and adapt as needed. In particular, ensure that the DEFAULT_CHALLENGE exists (or will exist).

Some of the configuration parameters are sensitive and are not included in the repository. They are loaded from an external file you need to create. It needs to contain a dict with the relevant OAuth parameters, and the secret key for the application. Use this as a template:

    SECRET_KEY = 'INSERT APPLICATION SECRET HERE'

    OSM = {
        'base_url': 'http://www.openstreetmap.org/api/0.6/',
        'request_token_url':
        'https://www.openstreetmap.org/oauth/request_token',
        'access_token_url': 'https://www.openstreetmap.org/oauth/access_token',
        'authorize_url': 'https://www.openstreetmap.org/oauth/authorize',
        'consumer_key': 'INSERT CONSUMER KEY HERE',
        'consumer_secret': 'INSERT CONSUMER SECRET HERE'
    }

Then, create an environment variable `MAPROULETTE_SECRET_SETTINGS` to point to this file:

    export MAPROULETTE_SECRET_SETTINGS='/path/to/maproulette-dev-secrets.py'

#### Create the database and mock data
Now we're ready to generate the database tables from the model:

    python manage.py create_db

You may want to load some mock challenges and tasks:

    python manage.py create_testdata

#### Compile the client Javascript
The last step is to compile the client Javascript from the [React JSX](http://facebook.github.io/react/docs/jsx-in-depth.html). For this you need `react-tools` which is installed using [npm](https://www.npmjs.org/). _This step is optional if you will not be working on the client, having the Javascript available is strictly not necessary._ 

    npm install -g react-tools

Then, you can either compile the JSX file once so as to have it available to the client:

    cat /path/to/maproulette/jsx/maproulette.js | jsx > /path/to/maproulette/maproulette/static/js/maproulette.js

If you want to work on the client, you will probably want to make use of the watch mode that `jsx` offers, so any change to the JSX file is picked up and the Javascript file recompiled: 

    jsx --watch /path/to/maproulette/jsx /path/to/maproulette/maproulette/static/js

#### Run the server
Finally, run the server:

    python manage.py runserver

At this point you should see:

* Running on http://0.0.0.0:5000/
* Restarting with reloader

And you should have a MapRoulette instance at [http://localhost:5000/](http://localhost:5000/)


