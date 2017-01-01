### Using PIP
- From WinPython\scripts\ folder, run "cmd.bat" (now python.exe is available on the PATH)
- Cannot run directly: http://stackoverflow.com/questions/24627525/fatal-error-in-launcher-unable-to-create-process-using-c-program-files-x86
- then can use normally> python -m pip install scipy
- or to upgrade package> python -m pip install --upgrade scipy

### Upgrade all current packages with PIP
- python -m pip freeze > requirements.txt
- python -m pip install -r requirements.txt --upgrade
http://stackoverflow.com/a/33667992/5452781

### Upgrading scipy
- Download wheel file http://www.lfd.uci.edu/~gohlke/pythonlibs/#scipy
- copy to pip scripts folder
> python -m pip install scipy-0.18.1-cp27-cp27m-win_amd64.whl
Error "IOError: [Errno 13] Permission denied: '\\python-2.7.10.amd64\\lib\\site-packages\\numpy\\core\\_dotblas.pyd'"
- File locked, close all pythons, including IDE's (Spyder)
