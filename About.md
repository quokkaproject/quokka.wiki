Quokka project
===============================================

### Flask and MongoDB powered CMS
#### (alpha version, work in progress)

![logo](https://raw.github.com/pythonhub/quokka/master/docs/logo.png)


Quokka is a flexible content management platform powered by Python, Flask and MongoDB.

Quokka provides a "full-stack" Flask application plus a bunch of selected extensions to provide all the needed CMS admin features and a flexible-easy way to extend the platform with **quokka-modules** built following the Flask **Blueprints** pattern.


Current features
================
- Customizable admin interface
- Export data to json or csv
- Channel based content organization with multi-level unlimited nested channels (MPTT)
- Beauty urls and SMART-SLUG
- Default basic website theme based on zurb.foundation css framework
- Extensible with Flask Blueprints modules
- Management commands
- Celery ready
- Blog/News posting app
- Comments
- Role Based Access control for content and admin interface
- Admin file browser
- Tinymce WISIWYG Editor
- Mobile detect middleware (if needed, default is responsible)
- Multi themes based in [Flask themes](https://flask-themes2.readthedocs.org/en/latest/)