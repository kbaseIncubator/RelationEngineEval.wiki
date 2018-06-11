### Starting up

connect

    (orientdb) docker exec -it orientdb /orientdb/bin/console.sh

    OrientDB console v.3.0.1 - Veloce (build d31da1499f29f04af751d0a8ad108152b2593c8b, branch develop) 
    https://www.orientdb.com
    Type 'help' to display all the supported commands.
    orientdb> sh: tput: not found
    orientdb> connect remote:localhost root root
    OK
    orientdb {server=remote:localhost}> list connections

    +----+----+----------------+------+-------------------+--------+----+-----------+--------+
    |#   |ID  |REMOTE_ADDRESS  |PROTOC|LAST_OPERATION_ON  |DATABASE|USER|COMMAND    |TOT_REQS|
    +----+----+----------------+------+-------------------+--------+----+-----------+--------+
    |0   |2   |/127.0.0.1:43434|binary|2018-06-08 10:34:32|-       |-   |Server Info|2       |
    +----+----+----------------+------+-------------------+--------+----+-----------+--------+

    orientdb {server=remote:localhost}> list databases

    Found 0 databases:

create database

    orientdb {server=remote:localhost}> create database remote:/orientdb/databases/learning root root

    Creating database [remote:/orientdb/databases/learning] using the storage type [PLOCAL]...
    Database created successfully.

    Current database is: remote:/orientdb/databases/learning
    orientdb {db=learning}> list databases

    Found 1 databases:

    * learning 

    orientdb {db=learning}> 

reconnecting to the existing database

    orientdb {db=learning}> exit

    (orientdb) docker exec -it orientdb /orientdb/bin/console.sh

    OrientDB console v.3.0.1 - Veloce (build d31da1499f29f04af751d0a8ad108152b2593c8b, branch develop) 
    https://www.orientdb.com
    Type 'help' to display all the supported commands.
    orientdb> sh: tput: not found
    orientdb> connect remote:localhost/orient/database/learning root root

    Connecting to database [remote:localhost/orient/database/learning] with user 'root'...OK
    orientdb {db=learning}> 

## [Graphical database](https://orientdb.com/docs/last/Tutorial-Working-with-graphs.html)

### Nodes (Vertices)

OrientDB comes with a vertex class, V, that can be extended.    It basically has the minimal information for a node- a name and connecting edges.   

    orientdb {db=learning}> CREATE CLASS GENE EXTENDS V

    Class created successfully.

creating a node - apparently additional data fields are fluid, like perl hashs

    orientdb {db=learning}> CREATE VERTEX gene SET name='Fltz', function='does something'

    Created vertex '[gene#14:0{name:Fltz,function:does something} v1]' in 0.022000 sec(s).

create another

    orientdb {db=learning}> CREATE VERTEX gene SET name='Yxrb', reference='who knows'

    Created vertex '[gene#14:1{name:Yxrb,reference:who knows} v1]' in 0.006000 sec(s).

lets look at what we have so far

    orientdb {db=learning}> SELECT FROM gene

    +----+-----+------+----+--------------+---------+
    |#   |@RID |@CLASS|name|function      |reference|
    +----+-----+------+----+--------------+---------+
    |0   |#14:0|gene  |Fltz|does something|         |
    |1   |#14:1|gene  |Yxrb|              |who knows|
    +----+-----+------+----+--------------+---------+

    2 item(s) found. Query executed in 0.004 sec(s).

Each vertex gets a unique id (@RID).
lets create a genome class of nodes while we're at it

    orientdb {db=learning}> CREATE CLASS genome EXTENDS V

    Class created successfully.

    orientdb {db=learning}> CREATE VERTEX genome SET name='ecoli', type='bug'

    Created vertex '[genome#15:0{name:ecoli,type:bug} v1]' in 0.022000 sec(s).

### Edges

Like vertices, the edge class is a minimal structure that contains references to the two vertices the edge links, and can be extended

    orientdb {db=learning}>  CREATE CLASS resides_in EXTENDS E

    Class created successfully.

Edges can be created by giving *@RID*s of the two vertices, or by putting subselects into the CREATE command

    orientdb {db=learning}> CREATE EDGE resides_in FROM (SELECT FROM gene WHERE name='Fltz' ) TO (SELECT FROM genome WHERE name = 'ecoli' )

    +----+-----+----------+-----+-----+
    |#   |@RID |@CLASS    |out  |in   |
    +----+-----+----------+-----+-----+
    |0   |#16:0|resides_in|#14:0|#15:0|
    +----+-----+----------+-----+-----+
    Created '1' edges in 0.012000 sec(s).

Here's where I run into a problem.   According to [the documentation](https://orientdb.com/docs/last/Tutorial-Working-with-graphs.html) this is supposed to work, but it hangs for me and I get a timeout

    orientdb {db=learning}> SELECT IN() FROM genome WHERE name='ecoli'

however, the edge connection was made and shows up in genome

    orientdb {db=learning}> SELECT FROM genome 

    +----+-----+------+-----+----+-------------+
    |#   |@RID |@CLASS|name |type|in_resides_in|
    +----+-----+------+-----+----+-------------+
    |0   |#15:0|genome|ecoli|bug |[#16:0]      |
    +----+-----+------+-----+----+-------------+

    1 item(s) found. Query executed in 0.024 sec(s).

and the incoming link can be selected 

    orientdb {db=learning}> SELECT in_resides_in FROM genome WHERE name='ecoli'

    +----+-------------+
    |#   |in_resides_in|
    +----+-------------+
    |0   |[#16:0]      |
    +----+-------------+

    1 item(s) found. Query executed in 0.006 sec(s).

Looks like maybe the IN() function has problems.  But the EXPAND() function works:

    orientdb {db=learning}> SELECT EXPAND( in_resides_in ) FROM genome WHERE name='ecoli'

    +----+-----+----------+-----+-----+
    |#   |@RID |@CLASS    |out  |in   |
    +----+-----+----------+-----+-----+
    |0   |#16:0|resides_in|#14:0|#15:0|
    +----+-----+----------+-----+-----+

    1 item(s) found. Query executed in 0.01 sec(s).

[text](url)