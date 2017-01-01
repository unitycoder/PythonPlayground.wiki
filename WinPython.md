### Using PIP
- From WinPython\scripts\ folder, run "cmd.bat" (now python.exe is available on the PATH)
- Cannot run directly: http://stackoverflow.com/questions/24627525/fatal-error-in-launcher-unable-to-create-process-using-c-program-files-x86
- then can use normally> python -m pip install scipy
- or to upgrade package> python -m pip install --upgrade scipy

### Upgrade all current packages with PIP
- python -m pip freeze > requirements.txt
- python -m pip install -r requirements.txt --upgrade
http://stackoverflow.com/a/33667992/5452781
