## Fedora install

All commands need be run as admin user (root or using sudo). 

### System dependencies

```console
dnf install gcc-c++ gtk+-devel wxPython python2-tkinter libpng2
dnf install https://rpmfind.net/linux/Mandriva/devel/cooker/x86_64/media/contrib/release/lib64jpeg8-8d-1-mdv2012.0.x86_64.rpm
```

### Environment dependencies

```console
pip install cx_Freeze numpy pyfits pillow imageio 
pip install -U -f https://extras.wxpython.org/wxPython4/extras/linux/gtk3/ubuntu-16.04 wxPython
```
