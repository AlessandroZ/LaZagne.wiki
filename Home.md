__The LaZagne Project !!!__
==

Requirements
----
To compile the source code, some external libraries are required.

* For Windows
	* Python 2.7
	* Colorama (for the Console colors): https://pypi.python.org/pypi/colorama
	* Python for Windows Extensions: http://sourceforge.net/projects/pywin32/
	* PyCrypto: pip install pycrypto
	* Impacket (for Windows hashes + LSA Secrets): https://github.com/CoreSecurity/impacket
	* Pyasn1 (for ASN1 decoding): https://pypi.python.org/pypi/pyasn1/
	* Microsoft Visual C++ 2010 Redistributable Package (x86): https://www.microsoft.com/en-us/download/details.aspx?id=5555
	* RPYC (for interprocesses communication): https://pypi.python.org/pypi/rpyc

* For Linux	
	* Python 2.7
	* Argparse
	* PyCrypto: https://www.dlitz.net/software/pycrypto/
	* Dbus (Pidgin)
	* Pyasn1 (for ASN1 decoding): https://pypi.python.org/pypi/pyasn1/
	* Python Gnome keyring: apt-get install python-gnomekeyring
	* Python-kde4 (Kwallet): apt-get install python-kde4