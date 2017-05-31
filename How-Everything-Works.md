_Note: This is a living document, and it's encouraged to add to this as problems arise / new things are added._

# General

AddressIQ is a web application built primarily using [Python](http://python.org) and [PostgreSQL](http://www.postgresql.org/). The codebase uses the Flask web development framework throughout. Two other key libraries are [psycopg2](http://initd.org/psycopg/) and [sqlalchemy](http://www.sqlalchemy.org/), which together provide the interface to the Postgres database. 

# How to Develop:

AddressIQ was developed as an open-source project. The code is hosted on GitHub at https://github.com/codeforamerica/address-iq. 

## Git:
We used [git](http://git-scm.com/), a version control system, to manage the codebase. It is strongly recommended to continue using git to manage any future source code changes. The benefits include being able to work more easily with multiple developers, and maintaining a history of code changes and reasons for those changes. 

Below are some resources for help in using git and GitHub:

*Resources*:

* [Try Git](https://try.github.io/levels/1/challenges/1)
* [GitHub for Windows](https://windows.github.com/)
* [GitHub for Mac](https://mac.github.com/) 
* [Pro Git](http://git-scm.com/book/en/v2) book

## Local Version

The following should be enough information to set you up with a local version of AddressIQ that can be used in development. AddressIQ was originally developed using Mac OS X, but the same principles used should apply to these instructions on other platforms - particularly Unix-based ones.

### Recommended Python Development environment

* **Install [Python 2.7](https://www.python.org/downloads/).** You can use the preceding link to find downloads, or install it using your favorite package manager (i.e., [Homebrew](https://github.com/Homebrew/homebrew) for OS X, `yum` or `apt-get` for Linux systems).
* **Install [PostgreSQL](http://www.postgresql.org/).** If using a Mac OS or Linux, [click here](https://github.com/codeforamerica/howto/blob/master/PostgreSQL.md) for a tutorial on setting up PostgreSQL. If you are on Mac OS, you can easily get started with PostgreSQL using [Postgres.app](https://postgresapp.com/). On Windows, [this link](http://www.postgresql.org/download/windows/) appears to be your best bet.
* **Setup a virtualenv.** [These instructions](https://github.com/codeforamerica/howto/blob/master/Python-Virtualenv.md) set you up with the pre-requisites for a virtualenv and explain why it is valuable. It is also recommended to use [virtualenvwrapper](http://virtualenvwrapper.readthedocs.org/en/latest/), a set of extensions to virtualenv. Later instructions will assume that you are using virtualenvwrapper.
* Set your **environment variables** per the following [section](#environment-variables).

#### Anaconda/Miniconda Users

Of course you can use Anaconda or Miniconda instead of using virtualenv if you are more comfortable in that environment:

* Create a new environment, e.g. `conda create --name address-iq python=2.7`.
* Define the [following environment variables](#environment-variables) using [conda saved environment variables](https://conda.io/docs/using/envs.html#saved-environment-variables).
* Activate your environment, e.g. `source activate address-iq`.

### Creating the AddressIQ Database

* Create a PostgreSQL database named address_iq `createdb address_iq`.
* Run the [alembic](http://alembic.zzzcomputing.com/en/latest/) database migrations `alembic upgrade head`.

### Running the Application

* If you haven't already, install python dependencies by running `pip install -r requirements.txt`. 
* Run `python generate_data.py` a few times to generate sample data in your database.
* Run `cat setup_standardized_addresses.sql | psql $DATABASE_URL` to run the script that standardizes addresses.
* Run `python count_calls_for_service.py` to pre-process data for the browse page.
* Run `cat setup_search.sql | psql $DATABASE_URL` to run the script that creates the search index.
* Before running the app, make sure everything works by running tests `python tests.py`.
* Run `python app.py` to run the development version of the server.
* Visit 'http://localhost:5000' to view your local version of the page.

## Necessary Scripts to Run

* **setup_standardized_addresses.sql**: Creates views with standardized version of addresses in incident tables. 
* **count_calls_for_service.py**: Populates the address_summaries table which powers the browse page.

## Environment Variables

These can either be manually exported, or added to a postactivate file if using virtualenvwrapper.

* **SECRET_KEY**: a secret key used for the session. Visit [this link](http://flask.pocoo.org/docs/0.10/quickstart/#sessions) to find a good way to generate one.
* **APP_SETTINGS**: This chooses which config from config.py is used. It should equal "config.DevelopmentConfig" in development.
* **DATABASE_URL**: This is a url representing the path to the database. Information on the expected format available at: http://docs.sqlalchemy.org/en/rel_0_9/core/engines.html
* **BROWSERID_URL**: This is the url the page is being accessed at, which is confirmed by Persona on login. If you can't login, this is likely set incorrectly. For local development, it should equal "http://localhost:5000". On production, make sure that the port is specified (correctly), and that http/https is correctly set, and that the domain matches the way it's being accessed.
* **GOOGLE_PRIVATE_KEY**: This is the private key for a Google Drive service account.
* **GOOGLE_CLIENT_EMAIL**: This is the client email for a Google Drive service account.
* **GOOGLE_SPREADSHEET_ID**: This is the spreadsheet id for the spreadsheet used to control authorization.

Note: in the Long Beach deployment configuration, these variables are set in clb_config.py rather than as environment variables.

# Additional Resources

* ["Try Git" Interactive Tutorial](https://try.github.io/levels/1/challenges/1)
* [The Official Flask Tutorial](http://flask.pocoo.org/docs/0.10/tutorial/#tutorial)