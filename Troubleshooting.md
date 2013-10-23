# How to fix commom problems

### When uploading an image IOError: jpeg encoder not found

To fix that problem do the following:  

**Ubuntu/Debian**
```
sudo apt-get install libjpeg-dev python-imaging

## Fix Error Ubuntu:
sudo ln -s /usr/lib/`uname -i`-linux-gnu/libfreetype.so /usr/lib/
sudo ln -s /usr/lib/`uname -i`-linux-gnu/libjpeg.so /usr/lib/
sudo ln -s /usr/lib/`uname -i`-linux-gnu/libz.so /usr/lib/

```

**Centos** 
```
sudo yum install -y libjpeg-devel
```

**OpenSUSE**
```
zypper in -y libjpeg8-devel python-imaging
```

Now activate your quokka virtual env and reinstall Pillow

```
$ source quokka-env/bin/activate
(quokka-env)...$ pip install -I PIL
```

Restart Quokka server and done!

