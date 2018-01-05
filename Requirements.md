Requirements
----
To compile the source code, some external libraries are required. _**Python 2.7**_ is needed to compile the project on both system. 

* For Windows
	* Microsoft Visual C++ Compiler for Python 2.7: https://www.microsoft.com/en-us/download/details.aspx?id=44266
	* `pip install pycrypto pyasn1 psutil`
	* `pip install https://github.com/n1nj4sec/memorpy/archive/master.zip`

* For Linux
	* `pip install pycrypto pyasn1`
	* `pip install https://github.com/n1nj4sec/memorpy/archive/master.zip`
	* `apt-get install python-gnomekeyring python-kde4 python-dbus`

* For Mac
	* `pip install pycrypto pyasn1`