# sys.path contains paths from PYTHONPATH

as sys.path includes PYTHONPATH contents, so you can add package path in PYTHONPATH variable.

PYTHONPATH should be a environment variable(export it so that it becomes environment variable, remember if it is a SHELL variable, then it will not get added to sys.path )
```
$ cat ~/.bashrc
export PYTHONPATH="/usr/sap/ICB/home/dev/python-sampleproject/:/usr/sap/ICB/home/backend/"
```

then you will be able to see this path in sys.path
```
$ python
Python 2.7.13 (default, Jan 11 2017, 10:56:06) [GCC] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import sys
>>> sys.path
['', '/usr/sap/ICB/home/dev/python-sampleproject', '/usr/sap/ICB/home/backend', '/usr/lib/python27.zip', '/usr/lib64/python2.7', '/usr/lib64/python2.7/plat-linux2', '/usr/lib64/python2.7/lib-tk', '/usr/lib64/python2.7/lib-old', '/usr/lib64/python2.7/lib-dynload', '/root/.local/lib/python2.7/site-packages', '/usr/lib64/python2.7/site-packages', '/usr/local/lib64/python2.7/site-packages', '/usr/local/lib/python2.7/site-packages', '/usr/lib64/python2.7/site-packages/gtk-2.0', '/usr/lib/python2.7/site-packages']
```
in above, you notice that PYTHONPATH( `'/usr/sap/ICB/home/dev/python-sampleproject', '/usr/sap/ICB/home/backend'`  ) are available in sys.path
<br>
Reference :<br> 
https://unix.stackexchange.com/questions/446741/pythonpath-and-sys-path-dont-seems-to-match


# how import works 

nobody can explain better than this,

http://kronosapiens.github.io/blog/2014/07/28/understanding-package-imports-in-python.html


# have project path added in PYTHONPATH
# 


