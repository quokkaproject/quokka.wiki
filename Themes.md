### How Quokka select themes

By default Quokka tries to render templates inside the theme folder specified in DEFAULT_THEME settings variable, you can specify this value in your local settings file or via admin interface under config menu.

Every **Content** or **Channel** is rendered against a list of themes and a list of template paths, this is because you can have multiple themes in your app, different theme by each **Channel**. 

### Writing Themes

A theme is simply a folder containing static media (like CSS files, images, and JavaScript) and Jinja2 templates, with some metadata. A theme folder should look something like this:

```bash
my_theme
├── info.json
├── license.txt
├── static
│   └── style.css
└── templates
    ├── layout.html
    └── index.html
```

The info.json file contains the theme’s metadata, so that the application can provide a nice switching interface if necessary. license.txt is optional and contains the full text of the theme’s license. static is served directly to clients, and templates contains the Jinja2 template files.

Note that exactly what templates you need to create will vary between applications. Check the application’s docs (or source code) to see what you need.

#### Writing Templates
Flask uses the Jinja2 template engine, so you should read [its documentation](http://jinja.pocoo.org/2/documentation/templates) to learn about the actual syntax of the templates.

All templates loaded from a theme will have a global function named theme available to look up the theme’s templates. For example, if you want to extend, import, or include another template from your theme, you can use ***theme(template_name)***, like this:

```
{% extends theme('layout.html') %}
{% from theme('_helpers.html') import form_field %}
```

If the template you requested doesn’t exist within the theme, it will fall back to using the application’s template. If you pass false as the second parameter, it will only return the theme’s template.

```
{% include theme('header.html', false) %}
```

You can still import/include templates from the application, though. Just use the tag without calling theme.

```
{% from '_helpers.html' import link_to %}
{% include '_jquery.html' %}
```

You can also get the URL for the theme’s media files with the theme_static function:

```
<link rel=stylesheet href="{{ theme_static('style.css') }}">
```

If you want to get information about the currently active theme, you can do that with the **theme_get_info** function:

```
This theme is <a href="{{ theme_get_info('website'}}">
  <b>{{ theme_get_info('name') }}</b>
</a>
```

If you want to include things which might or might not be in your theme, you can do something like this:

```
This theme is <a href="{{ theme_get_info('website'}}">
  <b>{{ theme_get_info('name') }}</b>
  {%- if theme_get_info('version') != "" %}
    <b>({{ theme_get_info('version') }})</b>
  {% endif -%}
</a>
```

By default, this will first check if that’s direct theme information, then it will check if it’s part of the options dictionary of the theme.

### info.json Fields

- application : required
    This is the application’s identifier. Exactly what identifier you need to use varies between applications.
- identifier : required
    The theme’s identifier. It should be a Python identifier (starts with a letter or underscore, the rest can be letters, underscores, or numbers) and should match the name of the theme’s folder.
- name : required
    A human-readable name for the theme.
- author : required
    The name of the theme’s author, that is, you. It does not have to include an e-mail address, and should be displayed verbatim.
- description
    A description of the theme in a few sentences. If you can write multiple languages, you can include additional fields in the form description_lc, where lc is a two-letter language code like es or de. They should contain the description, but in the indicated language.
- website
    The URL of the theme’s Web site. This can be a Web site specifically for this theme, Web site for a collection of themes that includes this theme, or just the author’s Web site.
- license
    A simple phrase indicating your theme’s license, like GPL, MIT/X11, Public Domain, or Creative Commons BY-SA 3.0. You can put the full license’s text in the license.txt file.
- license_url
    If you don’t want to include the full text in the license.txt file, you can include a URL for a Web site where the text can be viewed. This is good for long licenses like the GPL or Creative Commons licenses.
- preview
    A preview image for the theme. This should be the filename for an image within the static directory.
- doctype
    The version of HTML used by the theme. It can be html4, html5, or xhtml. The application can use this to do things like switch the output format of a markup generator. (The default if this is left out is html5 to be safe. HTML5 is used by the majority of Flask users, so it’s best to use it.)
- version
    This is simply to make it easier to distinguish between what version of your theme people are using. It’s up to the theme/layout to decide whether or not to show this, though.
- options
    If this is given, it should be a dictionary (object in JSON parlance) containing application-specific options. You will need to check the application’s docs to see what options it uses. (For example, an application like a pastebin or wiki that highlights source code may want the theme to specify a default Pygments style in the options.)


### Tips for Theme Writers

Always specify a doctype.  
- Remember that you have to use double-quotes with strings in JSON.  
- Look at the non-theme templates provided with the application. See how they interact.  
- Remember that most of the time, you can alter the application’s appearance completely just by changing the layout template and the style.

### Rendering Templates
Once you have the themes set up, you can call in to the theme machinery with render_theme_template. It works like render_template, but takes a theme parameter before the template name. Also, static_file_url will generate a URL to the given static file.

When you call render_theme_template, it sets the “active template” to the given theme, even if you have to fall back to rendering the application’s template. That way, if you have a template like by_year.html that isn’t defined by the current theme, you can still

- extend ({% extends theme('layout.html') %})
- include ({% include theme('archive_header.html') %})
- import ({% from theme('_helpers.html') import show_post %})

templates defined by the theme. This way, the theme author doesn’t have to implement every possible template - they can define templates like the layout, and showing posts, and things like that, and the application-provided templates can use those building blocks to form the more complicated pages.


