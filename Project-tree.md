Project tree
============
```bash
.
quokka
├── AUTHORS
├── docs
│   ├── admin_list.png
│   ├── admin_overview.png
│   ├── avatar.png
│   ├── flask_powered.png
│   ├── logo_old2.png
│   ├── logo_old.png
│   ├── logo.png
│   ├── mongo_powered.jpg
│   ├── pythonhub_mini.png
│   ├── python_powered.png
│   ├── quokka_new_macot_only.png
│   ├── quokka_new_macot.png
│   ├── _themes
│   └── tree.txt
├── LICENSE
├── Makefile
├── manage.py
├── MANIFEST.in
├── quokka
│   ├── babel
│   │   ├── babel.bat
│   │   ├── babel.ini
│   │   ├── babel.sh
│   │   └── quokka.pot
│   ├── contrib
│   │   ├── __init__.py
│   │   └── scripts
│   │       ├── setup-quokka-nginx-uwsgi-opensuse.sh
│   │       └── setup-quokka-nginx-uwsgi-ubuntu.sh
│   ├── core
│   │   ├── admin
│   │   │   ├── __init__.py
│   │   │   ├── __init__.pyc
│   │   │   ├── models.py
│   │   │   ├── models.pyc
│   │   │   ├── views.py
│   │   │   └── views.pyc
│   │   ├── app.py
│   │   ├── app.pyc
│   │   ├── db.py
│   │   ├── db.pyc
│   │   ├── __init__.py
│   │   ├── __init__.pyc
│   │   ├── middleware.py
│   │   ├── models.py
│   │   ├── models.pyc
│   │   ├── templates.py
│   │   ├── templates.pyc
│   │   ├── views.py
│   │   ├── views.pyc
│   │   └── widgets.py
│   ├── example.local_settings.py
│   ├── ext
│   │   ├── babel.py
│   │   ├── babel.pyc
│   │   ├── before_request.py
│   │   ├── before_request.pyc
│   │   ├── blueprints.py
│   │   ├── blueprints.pyc
│   │   ├── context_processors.py
│   │   ├── context_processors.pyc
│   │   ├── error_handlers.py
│   │   ├── error_handlers.pyc
│   │   ├── fixtures.py
│   │   ├── fixtures.pyc
│   │   ├── generic.py
│   │   ├── generic.pyc
│   │   ├── __init__.py
│   │   ├── __init__.pyc
│   │   ├── template_filters.py
│   │   ├── template_filters.pyc
│   │   ├── themes.py
│   │   ├── themes.pyc
│   │   ├── views.py
│   │   └── views.pyc
│   ├── __init__.py
│   ├── __init__.pyc
│   ├── media
│   │   ├── files
│   │   └── images
│   ├── modules
│   │   ├── accounts
│   │   │   ├── admin.py
│   │   │   ├── admin.pyc
│   │   │   ├── commands.py
│   │   │   ├── commands.pyc
│   │   │   ├── __init__.py
│   │   │   ├── __init__.pyc
│   │   │   ├── models.py
│   │   │   └── models.pyc
│   │   ├── __init__.py
│   │   ├── __init__.pyc
│   │   └── posts
│   │       ├── admin.py
│   │       ├── admin.pyc
│   │       ├── commands.py
│   │       ├── commands.pyc
│   │       ├── __init__.py
│   │       ├── __init__.pyc
│   │       ├── models.py
│   │       ├── models.pyc
│   │       ├── tasks.py
│   │       └── template_filters.py
│   ├── settings.py
│   ├── settings.pyc
│   ├── static
│   │   ├── admin
│   │   │   └── custom.js
│   │   ├── css
│   │   │   └── main.css
│   │   ├── favicon.ico
│   │   ├── img
│   │   │   └── logo.png
│   │   ├── js
│   │   │   └── main.js
│   │   ├── robots.txt
│   │   └── tinymce
│   │       ├── langs
│   │       │   └── readme.md
│   │       ├── license.txt
│   │       ├── plugins
│   │       │   ├── advlist
│   │       │   │   └── plugin.min.js
│   │       │   ├── anchor
│   │       │   │   └── plugin.min.js
│   │       │   ├── autolink
│   │       │   │   └── plugin.min.js
│   │       │   ├── autoresize
│   │       │   │   └── plugin.min.js
│   │       │   ├── autosave
│   │       │   │   └── plugin.min.js
│   │       │   ├── bbcode
│   │       │   │   └── plugin.min.js
│   │       │   ├── charmap
│   │       │   │   └── plugin.min.js
│   │       │   ├── code
│   │       │   │   └── plugin.min.js
│   │       │   ├── compat3x
│   │       │   │   ├── editable_selects.js
│   │       │   │   ├── form_utils.js
│   │       │   │   ├── mctabs.js
│   │       │   │   ├── tiny_mce_popup.js
│   │       │   │   └── validate.js
│   │       │   ├── contextmenu
│   │       │   │   └── plugin.min.js
│   │       │   ├── directionality
│   │       │   │   └── plugin.min.js
│   │       │   ├── emoticons
│   │       │   │   ├── img
│   │       │   │   │   ├── smiley-cool.gif
│   │       │   │   │   ├── smiley-cry.gif
│   │       │   │   │   ├── smiley-embarassed.gif
│   │       │   │   │   ├── smiley-foot-in-mouth.gif
│   │       │   │   │   ├── smiley-frown.gif
│   │       │   │   │   ├── smiley-innocent.gif
│   │       │   │   │   ├── smiley-kiss.gif
│   │       │   │   │   ├── smiley-laughing.gif
│   │       │   │   │   ├── smiley-money-mouth.gif
│   │       │   │   │   ├── smiley-sealed.gif
│   │       │   │   │   ├── smiley-smile.gif
│   │       │   │   │   ├── smiley-surprised.gif
│   │       │   │   │   ├── smiley-tongue-out.gif
│   │       │   │   │   ├── smiley-undecided.gif
│   │       │   │   │   ├── smiley-wink.gif
│   │       │   │   │   └── smiley-yell.gif
│   │       │   │   └── plugin.min.js
│   │       │   ├── example
│   │       │   │   └── plugin.min.js
│   │       │   ├── example_dependency
│   │       │   │   └── plugin.min.js
│   │       │   ├── fullpage
│   │       │   │   └── plugin.min.js
│   │       │   ├── fullscreen
│   │       │   │   └── plugin.min.js
│   │       │   ├── hr
│   │       │   │   └── plugin.min.js
│   │       │   ├── image
│   │       │   │   └── plugin.min.js
│   │       │   ├── insertdatetime
│   │       │   │   └── plugin.min.js
│   │       │   ├── layer
│   │       │   │   └── plugin.min.js
│   │       │   ├── legacyoutput
│   │       │   │   └── plugin.min.js
│   │       │   ├── link
│   │       │   │   └── plugin.min.js
│   │       │   ├── lists
│   │       │   │   └── plugin.min.js
│   │       │   ├── media
│   │       │   │   ├── moxieplayer.swf
│   │       │   │   └── plugin.min.js
│   │       │   ├── nonbreaking
│   │       │   │   └── plugin.min.js
│   │       │   ├── noneditable
│   │       │   │   └── plugin.min.js
│   │       │   ├── pagebreak
│   │       │   │   └── plugin.min.js
│   │       │   ├── paste
│   │       │   │   └── plugin.min.js
│   │       │   ├── preview
│   │       │   │   └── plugin.min.js
│   │       │   ├── print
│   │       │   │   └── plugin.min.js
│   │       │   ├── save
│   │       │   │   └── plugin.min.js
│   │       │   ├── searchreplace
│   │       │   │   └── plugin.min.js
│   │       │   ├── spellchecker
│   │       │   │   └── plugin.min.js
│   │       │   ├── tabfocus
│   │       │   │   └── plugin.min.js
│   │       │   ├── table
│   │       │   │   └── plugin.min.js
│   │       │   ├── template
│   │       │   │   └── plugin.min.js
│   │       │   ├── textcolor
│   │       │   │   └── plugin.min.js
│   │       │   ├── visualblocks
│   │       │   │   ├── css
│   │       │   │   │   └── visualblocks.css
│   │       │   │   └── plugin.min.js
│   │       │   ├── visualchars
│   │       │   │   └── plugin.min.js
│   │       │   └── wordcount
│   │       │       └── plugin.min.js
│   │       ├── skins
│   │       │   └── lightgray
│   │       │       ├── content.inline.min.css
│   │       │       ├── content.min.css
│   │       │       ├── fonts
│   │       │       │   ├── icomoon.eot
│   │       │       │   ├── icomoon-small.eot
│   │       │       │   ├── icomoon-small.svg
│   │       │       │   ├── icomoon-small.ttf
│   │       │       │   ├── icomoon-small.woff
│   │       │       │   ├── icomoon.svg
│   │       │       │   ├── icomoon.ttf
│   │       │       │   ├── icomoon.woff
│   │       │       │   └── readme.md
│   │       │       ├── img
│   │       │       │   ├── anchor.gif
│   │       │       │   ├── loader.gif
│   │       │       │   ├── object.gif
│   │       │       │   ├── trans.gif
│   │       │       │   └── wline.gif
│   │       │       ├── skin.ie7.min.css
│   │       │       └── skin.min.css
│   │       ├── themes
│   │       │   └── modern
│   │       │       └── theme.min.js
│   │       └── tinymce.min.js
│   ├── templates
│   │   ├── admin
│   │   │   ├── base.html
│   │   │   ├── custom
│   │   │   │   ├── create.html
│   │   │   │   ├── edit.html
│   │   │   │   └── _lib.html
│   │   │   ├── denied.html
│   │   │   └── index.html
│   │   ├── base.html
│   │   ├── content
│   │   │   ├── blog_list.html
│   │   │   ├── default_detail.html
│   │   │   ├── default_list.html
│   │   │   ├── detail.html
│   │   │   ├── grid_list.html
│   │   │   └── portal_list.html
│   │   ├── errors
│   │   │   ├── access_forbidden.html
│   │   │   ├── method_not_allowed.html
│   │   │   ├── page_not_found.html
│   │   │   └── server_error.html
│   │   ├── _forms.html
│   │   ├── _menu.html
│   │   └── security
│   │       ├── change_password.html
│   │       ├── email
│   │       │   ├── change_notice.html
│   │       │   ├── change_notice.txt
│   │       │   ├── confirmation_instructions.html
│   │       │   ├── confirmation_instructions.txt
│   │       │   ├── login_instructions.html
│   │       │   ├── login_instructions.txt
│   │       │   ├── reset_instructions.html
│   │       │   ├── reset_instructions.txt
│   │       │   ├── reset_notice.html
│   │       │   ├── reset_notice.txt
│   │       │   ├── welcome.html
│   │       │   └── welcome.txt
│   │       ├── forgot_password.html
│   │       ├── login_user.html
│   │       ├── _macros.html
│   │       ├── _menu.html
│   │       ├── _messages.html
│   │       ├── register_user.html
│   │       ├── reset_password.html
│   │       ├── send_confirmation.html
│   │       └── send_login.html
│   ├── tests
│   │   ├── __init__.py
│   │   ├── test_basic.py
│   │   └── test_text_utils.py
│   ├── test_settings.py
│   ├── themes
│   │   └── default
│   │       ├── favicon.ico
│   │       ├── img
│   │       │   └── logo.png
│   │       ├── info.json
│   │       ├── license.txt
│   │       ├── static
│   │       │   ├── css
│   │       │   │   └── main.css
│   │       │   └── js
│   │       │       └── main.js
│   │       └── templates
│   │           ├── base.html
│   │           ├── content
│   │           │   ├── blog_list.html
│   │           │   ├── default_detail.html
│   │           │   ├── default_list.html
│   │           │   ├── detail.html
│   │           │   ├── grid_list.html
│   │           │   └── portal_list.html
│   │           └── _helpers.html
│   └── utils
│       ├── dateformat.py
│       ├── __init__.py
│       ├── __init__.pyc
│       ├── populate.py
│       ├── populate.pyc
│       ├── routing.py
│       ├── routing.pyc
│       ├── settings.py
│       ├── text.py
│       ├── text.pyc
│       └── translation.py
├── README.md
├── requirements.txt
├── roadmap.md
├── run.py
├── runtests.py
├── setup.py
├── wsgi_gunicorn.py
├── wsgi.py
└── wsgi.pyc

88 directories, 261 files
```