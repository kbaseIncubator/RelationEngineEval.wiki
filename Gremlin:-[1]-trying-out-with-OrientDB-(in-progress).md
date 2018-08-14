[This appears to be a reasonably good language reference](http://gremlindocs.spmallette.documentup.com/)

***

Connecting to OrientDB 

    docker run -it --net=host orientdb:2.2.35 /bin/sh 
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

***

Added two more objects of a new class and some edges

    orientdb {db=learning}> select from gadget

    +----+------+------+------+------+--------+
    |#   |@RID  |@CLASS|name  |cat   |out_rel |
    +----+------+------+------+------+--------+
    |0   |#105:0|gadget|george|mouser|[#137:0]|
    |1   |#106:0|gadget|harry |purrer|[#138:0]|
    +----+------+------+------+------+--------+

now

    gremlin> g.V()
    ==>v(thing)[#73:0]
    ==>v(thing)[#74:0]
    ==>v(thing)[#75:0]
    ==>v(thing)[#76:0]
    ==>v(thing)[#77:0]
    ==>v(gadget)[#105:0]
    ==>v(gadget)[#106:0]

    gremlin> g.E()
    ==>e[#137:0][#105:0-rel->#73:0]
    ==>e[#138:0][#106:0-rel->#76:0]

retrieving a specific class

    gremlin> g.V('@class','gadget')
    ==>v(gadget)[#105:0]
    ==>v(gadget)[#106:0]

    gremlin> g.V('@class','thing') 
    ==>v(thing)[#73:0]
    ==>v(thing)[#74:0]
    ==>v(thing)[#75:0]
    ==>v(thing)[#76:0]
    ==>v(thing)[#77:0]
