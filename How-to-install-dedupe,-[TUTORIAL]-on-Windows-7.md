Here are some steps I took in successfully installing dedupe windows 7, without errors:

i. First, upgrade pip, to avoid yellow warnings or SSL certificate errors. If you don't update pip, you can use install commands with trusted flags: "pip install --trusted-host pypi.org --trusted-host files.pythonhosted.org <Put your-package-name here, eg 'numpy'>".

1.a. Install python 3.6 64 bit. https://www.python.org/downloads/release/python-360/

2.a. Install numpy. Cmd: "pip install numpy".

	2.b. Check if numpy installed. Cmd: "pip show numpy".

3.a. Install setuptools 40.6.2. Cmd: "python setuptools_dir/setup.py install". https://pypi.org/project/setuptools/

	3.b. Check if setuptools installed. Cmd: "pip show setuptools ".


4.) Install mingw32, download "mingw-get-setup.exe". https://osdn.net/projects/mingw/releases/


5.) Add the 2 lines below to a new file called distutils.cfg to python<version>/Lib/distils python installation. This will prevent "vcvarsall.bat"  error or "Visual C++ requirement" error. (Assuming the "distutils.cfg" file did not exist)

		line1: [build]
		line2: compiler=mingw32.exe 
                (Note: The ".exe" portion is very important here, and many other guidelines tend to leave this out! This will also help to prevent a NoneType Error.)
		
6.) Add mingw32 to environement path, or set path as typically "C:\MinGW\bin;" in cmd before installing dedupe by cmd. This will prevent critical "NoneType Error" (aka red errors related to certificate failure) at "dedupe" installation.

7.a. Install dedupe. Cmd: "python <location of [dedupe-github-master](https://github.com/dedupeio/dedupe)-folder>/setup.py install" (Note that pip install dedupe yields an error. Use the python command to install dedupe directly from dedupe repository)

	7.b. Check if dedupe installed. Cmd: "pip show dedupe".