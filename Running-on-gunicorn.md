Use the script located in contrib/script or

```
cd quokka_root_folder
gunicorn -w 4 -b 0.0.0.0:4000 wsgi_gunicorn:application
 ```
 
