You can customize the admin views or include new views on admin following the steps:

## Create a custom module

You can put this module anywhere in your Python Path, in example:

```bash
$ cd quokka-env/quokka/quokka
$ ls
settigns.py modules themes ...

$ mkdir custom
touch custom/__init__.py
touch custom/views.py

$ editor custom/views.py
```

So in your **views.py** put some views  

example

```python
# coding: utf-8

from quokka.core.admin.models import BaseView
from quokka.utils.routing import expose

class IndexView(BaseView):
    @expose("/")
    def index(self):
        context = {anything}
        return self.render('admin/index.html', **context)

class TestView(BaseView):
    @expose("/")
    def index(self):
        context = {anything}
        return self.render('admin/test.html', **context)
```


Now you can add in your custom [settings](Settings) file

```python
ADMIN_INDEX_VIEW = "quokka.custom.views:IndexView"

ADMIN_EXTRA_VIEWS = [
    {
        "module": "quokka.custom.views:TestView",
        "category": "Test",
        "name": "Test"
    }
]
```

## an example:

![dashboard](http://quokkaproject.org/images/admin_dashboard.png)
