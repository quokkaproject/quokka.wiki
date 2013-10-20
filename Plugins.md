Extending
==========

Quokka tries to implement the Django-ish way to implement **quokka-modules** it means that you can develop like this:

```bash
quokka/modules
│
└── posts
    ├── admin.py  - defines the admin pages
    ├── commands.py - create management commands here
    ├── __init__.py - define module and routes
    ├── models.py - define the Mongo Documents models
    ├── populate.py - optional example fixtures
    ├── tasks.py - Tasks is for celery tasks
    ├── template_filters.py - Jinja filters
    ├── templates
    │   └── posts
    │       ├── detail.html
    │       └── list.html
    └── static
    └── views.py - module views
```


> **Important** - read more about developing modules in the docs, to avoid name conflicts your module should follow the naming pattern described in docs.


Installing modules
===================
**There is no need to install** or include your modules in config files or change quokka code to load the module.

Just drop your module package in **quokka/modules** restart your server and done!

Quokka admin also provides a web interface for admin-users to install and ENABLE/DISABLE modules.
