# How to fix commom problems

### When uploading an image IOError: jpeg encoder not found

To fix that problem do the following:  

ubuntu/debian  
```
sudo apt-get install libjpeg-dev
```

Centos  
```
sudo yum install -y libjpeg-devel
```

Now activate your quokka virtual env and reinstall Pillow

```
$ source quokka-env/bin/activate
(quokka-env)...$ pip install -I PIL
```

Restart Quokka server and done!

