#### (alpha version, work in progress)

Installing and running
======================

> NOTE: Quokka was tested in Linux and MacOs running in virtual-env with Python 2.7.

> Requires Python 2.7+ (or Python 3.4.+).



> IMPORTANT: Use ```pip install -r requirements.txt``` to install dependencies, some packages are setted to specific versions.

#### On a Ubuntu/Debian/CentOS/OpenSUSE shell, do:

```bash
~/$ virtualenv quokka-env
~/$ ... creating virtualenv in quokka-env........
~/$ cd quokka-env
~/quokka-env$ source bin/activate
(quokka-env)~/quokka-env$ git clone https://github.com/pythonhub/quokka
(quokka-env)~/quokka-env$ ...cloning in to quokka
(quokka-env)~/quokka-env$ cd quokka
(quokka-env)~/quokka-env/quokka$ pip install -r requirements.txt
```

> Troubleshooting: If you have any problem installing PIL/Pillow on debian/ubuntu systems, please install **python-dev** sudo apt-get install python-dev. If any other problem installing please try [Troubleshooting page](Troubleshooting) or open an issue.


#### On a Windows (XP/Vista/7/8/+) machine 'cmd' prompt, do:
(Create a Virtualenv environment for the project)

```
C:\Users\MyUserName\quokka>virtualenv quokka-env
Using base prefix 'C:\\Python34'
New python executable in quokka-env\Scripts\python.exe
Installing setuptools, pip, wheel...done.
```


(Activate your quokka-env environment)

```
C:\Users\MyUserName\quokka>cd quokka-env\Scripts
C:\Users\MyUserName\quokka\quokka-env\Scripts activate
(quokka-env) C:\Users\MyUserName\quokka\quokka-env\Scripts
```

> NOTE: Please note that some errors may occur to use/activate virtualenv if your path for quokka-project PATH have spaces. Older versions of Windows (Yes, you're included XP) might cause this errors when having spaces in project PATH.

#### configure your DATABASE settings

> Note: You need to have mongoDB installed on your server, optionally you can use mongolab.

- [MongoDB Security](wiki/Mongo-DB-Security)
- [Settings in Quokka CMS](wiki/settings)

```bash
(quokka-env)~/quokka-env/quokka$ youreditor quokka/local_settings.py
######## YOUR EDITOR ################

MONGODB_SETTINGS = {'DB': "the_name_of_your_mongo_database"}

######################################
```

#### Test (optional)

> NOTE: Before running the tests you need to specify a database connection for tests in test_settings.py

```bash
(quokka-env)~/quokka-env/quokka$ python runtests.py
...
----------------------------------------------------------------------
Ran 400 tests in 0.230s

OK

```

#### Create a super user
```bash
(quokka-env)~/quokka-env/quokka$ python manage.py createsuperuser
Name: Input your name
Email: You@You.com
password: ***not1234***
```

#### Run
```bash
(quokka-env)~/quokka-env/quokka$ python manage.py runserver
17.07 17:06:24 werkzeug     INFO      * Running on http://127.0.0.1:5000/
## Or
(quokka-env)~/quokka-env/quokka$ python manage.py runserver --host 0.0.0.0
 * Running on http://0.0.0.0:5000/
```

#### Enjoy!

- Sample home page: http://localhost:5000
- Admin interface http://localhost:5000/admin

> NOTE: There are **make** commands available for testing: make test, running: make run and for shell: make shell

> NOTE: You have to setup your [smtp config](smtp-config) in order to have the user registration and remember password functions working 


Populating with sample data
===========================

You can populate Quokka **Channels**, **Users** and **Posts** with sample data

```bash
(quokka-env)~/quokka-env/quokka$ python manage.py populate
```

The above command will add some content and 3 users

- admin@example.com password: admin
- editor@example.com password: editor
- moderator@example.com password: moderator


## NOTE:

After installing you can have trouble uploading JPEG images in ubuntu

libjpeg-dev is required to be able to process jpegs with pillow (or PIL), so you need to install it and then recompile pillow. It also seems that libjpeg8-dev is needed on Ubuntu 14.04

If you're still using PIL then you should really be using pillow these days though, so first pip uninstall PIL before following these instructions to switch, or if you have a good reason for sticking with PIL then replace "pillow" with "PIL" in the below).

On Ubuntu:

# install libjpeg-dev with apt
    sudo apt-get install libjpeg-dev

# reinstall pillow
    pip install -I pillow

If that doesn't work, try one of the below, depending on whether you are on 64bit or 32bit Ubuntu (thanks Charles Offenbacher for pointing out this differs for 32bit).

For Ubuntu x64:

    sudo ln -s /usr/lib/x86_64-linux-gnu/libjpeg.so /usr/lib
    sudo ln -s /usr/lib/x86_64-linux-gnu/libfreetype.so /usr/lib
    sudo ln -s /usr/lib/x86_64-linux-gnu/libz.so /usr/lib

Or for Ubuntu 32bit:

    sudo ln -s /usr/lib/i386-linux-gnu/libjpeg.so /usr/lib/
    sudo ln -s /usr/lib/i386-linux-gnu/libfreetype.so.6 /usr/lib/
    sudo ln -s /usr/lib/i386-linux-gnu/libz.so /usr/lib/

Then reinstall pillow:

    pip install -I pillow