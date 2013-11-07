## Configuring app settings

By default Quokka loads settings from the file located at **quokka/settings.py** on this file there is several Python contants (defined in upper case) which is read by Flask on app initialization and put in **app.config** dictionary.

There is also a file called **quokka/test_settings** which is a default file for testing, and is there only for Travis CI and development purposes

### Customizing settings

You have 2 layers of settings customization, the later is the best one.

#### 1. Using **local_settings**

If you need to override any settings you can create a file located in **quokka/local_settings.py** (quokka provides an example.localsettings.py just rename and customize). Any UPPER_CASE_VALUE inserted on this file will be inserted or updated in app settings.

#### 2. Using environment variable to define settings path (recommended)

Create a file anywhere in your O.S, example: **/etc/quokka_settings.cfg**, the recommendation is to use the .cfg extension but the file is pure Python and any UPPER_CASE_VALUE will be inserted or updated in the app settings.

Flask docs [covers](http://flask.pocoo.org/docs/config/#configuring-from-files) how to export the path.

Example:

Inside your virtualenv context do

```bash
export QUOKKA_SETTINGS=/etc/quokka_settings.cfg
```

and then **/etc/quokka_settings.cfg**

```python
MONGODB_SETTINGS = {"DB": "my_database", "USERNAME": "myname", "PASSWORD": "123456"}
DEBUG = True
DEBUG_TOOLBAR_ENABLED = True
```

If you are contributing to Quokka and want to run tests you can also set the **test_settings**

```bash
export QUOKKATEST_SETTINGS=/path/test_settings.cfg
```

### uWSGI

If running uWSGI you can set the env var in your .ini file ```env = QUOKKA_SETTINGS=/path/to/quokka_settings.cfg```

```
root@QuokkaServer:~# cat /etc/uwsgi/quokka.ini 
[uwsgi]
chmod-socket = 666
virtualenv = /home/quokka/quokka-env
mount  = /=wsgi:application
chdir  = /home/quokka/quokka-env/quokka
socket = /home/quokka/quokka-env/quokka/logs/%n.socket
stats  = /home/quokka/quokka-env/quokka/logs/%n.stats.socket
logto  = /home/quokka/quokka-env/quokka/logs/%n.log
workers = 4
uid = quokka
gid = quokka
max-requests = 2000
limit-as = 512
reload-on-as = 256
reload-on-rss = 192
env = QUOKKA_SETTINGS=/home/quokka/quokka_settings.cfg
```

### Settings variables

**TODO: a table with all variables explained**