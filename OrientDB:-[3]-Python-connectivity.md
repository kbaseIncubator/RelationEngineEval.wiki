### installing what's needed

From https://orientdb.com/docs/last/PyOrient.html

(needed to get pip working on my Mac first)

    sudo -H pip install pyorient

### Testing Python Client

(moved testing to graph1)

install PyOrient

```
pip install --user pyorient
```

test script

```python
#!/usr/bin/env python                                                                                                                                                                         

import pyorient
from pprint import pprint, pformat

print "hai"
client = pyorient.OrientDB( "localhost", 2424 )
pprint(	client )
session_id = client.connect( "root", "********" )
pprint(	session_id )
print "bai"
```

failed

```
./test1.py
hai
<pyorient.orient.OrientDB object at 0x7ff73fb64350>
Traceback (most recent call last):
  File "./test1.py", line 13, in <module>
    session_id = client.connect( "root", "D1sOri3nted" )
  File "/homes/newyork/mccorkle/.local/lib/python2.7/site-packages/pyorient/orient.py", line 325, in connect
    return self.get_message("ConnectMessage") \
  File "/homes/newyork/mccorkle/.local/lib/python2.7/site-packages/pyorient/orient.py", line 540, in get_message
    message_instance = _Message(self._connection)\
  File "/homes/newyork/mccorkle/.local/lib/python2.7/site-packages/pyorient/messages/connection.py", line 17, in __init__
    super( ConnectMessage, self ).__init__(_orient_socket)
  File "/homes/newyork/mccorkle/.local/lib/python2.7/site-packages/pyorient/messages/base.py", line 24, in __init__
    sock.get_connection()
  File "/homes/newyork/mccorkle/.local/lib/python2.7/site-packages/pyorient/orient.py", line 78, in get_connection
    self.connect()
  File "/homes/newyork/mccorkle/.local/lib/python2.7/site-packages/pyorient/orient.py", line 103, in connect
    " is not supported yet by this client.", [])
pyorient.exceptions.PyOrientWrongProtocolVersionException: Protocol version 37 is not supported yet by this client.
```

A similar but older discussion [here ](https://github.com/mogui/pyorient/issues/61) seems to indicate that this means the python client version is not up-to-date with the orientdb server (v 3)

### Trying the version in the repo

https://github.com/orientechnologies/pyorient

```
git clone https://github.com/orientechnologies/pyorient
```

remove the pip version

```
pip uninstall pyorient
```

as per instructions [here](https://orientdb.com/docs/2.2.x/PyOrient.html)

```
cd pyclient
python setup.py install --user
```

test script failed again, same error.

***

The OrientDB web site directs forum Q/A traffic to stackoverflow tag = [orientdb] so I posted the question
[there](https://stackoverflow.com/questions/51386076/pyorient-client-reports-protocol-version-error-when-trying-to-connect-to-server)

the first reply links to this discussion in GitHub from last May:
https://github.com/mogui/pyorient/issues/270

the assertion is that the client will work with docker image server `orientdb:2.2.35`

okay!  This worked

```
docker run -d --name orientdb2_2_35 -p 2525:2424 -p 2580:2480 -e ORIENTDB_ROOT_PASSWORD=root orientdb:2.2.35
```

because the first (3.0.x) container is still running on the system, it was necessary for now to remap the ports, so we need here to use 2525 as the connection port. 

```python
#!/usr/bin/env python

import pyorient
from pprint import pprint, pformat


print "hai"

client = pyorient.OrientDB( "localhost", 2525 )

pprint( client )

session_id = client.connect( "root", "root" )

pprint( session_id )

print "bai"
```

gives us output

```
 ./test3.py
hai
<pyorient.orient.OrientDB object at 0x7fcc2f2f9350>
8
bai
```


