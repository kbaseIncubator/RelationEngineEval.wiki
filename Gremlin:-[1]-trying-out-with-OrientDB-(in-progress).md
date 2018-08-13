Connecting to OrientDB 

    docker run -it --net=host orientdb:2.2.35 /bin/sh/orientdb 
    # gremlin.sh
    /orientdb # gremlin.sh
    Aug 13, 2018 5:59:31 PM java.util.prefs.FileSystemPreferences$1 run
    INFO: Created user preferences directory.

             \,,,/
             (o o)
    -----oOOo-(_)-oOOo-----
    gremlin> 
    gremlin> g = new OrientGraph( "remote:localhost:2525/orientdb/databases/learning")

Previously, through the SQL console

    orientdb {db=learning}> select * from thing

    +----+-----+------+----+----+
    |#   |@RID |@CLASS|name|type|
    +----+-----+------+----+----+
    |0   |#73:0|thing |a   |1   |
    |1   |#74:0|thing |b   |1   |
    |2   |#75:0|thing |c   |1   |
    |3   |#76:0|thing |d   |2   |
    |4   |#77:0|thing |e   |2   |
    +----+-----+------+----+----+

Via gremlin:

    gremlin> g
    ==>orientgraph[remote:localhost:2525/orientdb/databases/learning]

    gremlin> g.V()
    ==>v(thing)[#73:0]
    ==>v(thing)[#74:0]
    ==>v(thing)[#75:0]
    ==>v(thing)[#76:0]
    ==>v(thing)[#77:0]

    gremlin> g.V().has("name")
    ==>v(thing)[#73:0]
    ==>v(thing)[#74:0]
    ==>v(thing)[#75:0]
    ==>v(thing)[#76:0]
    ==>v(thing)[#77:0]

    gremlin> g.V().has("name").name
    ==>a
    ==>b
    ==>c
    ==>d
    ==>e

[This appears to be a reasonably good language reference](http://gremlindocs.spmallette.documentup.com/)