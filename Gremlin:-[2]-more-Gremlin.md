This looks like a _very_ good and comprehensive tutorial on Gremlin

    https://kelvinlawrence.net/book/Gremlin-Graph-Guide.html

Gremlin is essentially [Groovy](http://groovy-lang.org/), which is enhanced Java.  Looks like many methods that result in large sets, lists, etc are _iterators_.

The Gremlin console has a hard-coded tutorial test db.    The tutorial above uses this graph db for instruction:

    wget https://raw.githubusercontent.com/krlawrence/graph/master/sample-data/air-routes.graphml

    gremlin.sh

             \,,,/
             (o o)
    -----oOOo-(3)-oOOo-----
    plugin activated: tinkerpop.server
    plugin activated: tinkerpop.utilities
    plugin activated: tinkerpop.tinkergraph
    gremlin> graph = TinkerGraph.open()
    ==>tinkergraph[vertices:0 edges:0]
    gremlin> graph.io( graphml() ).readGraph( 'air-routes.graphml' )
    ==>null
    gremlin> g = graph.traversal()
    ==>graphtraversalsource[tinkergraph[vertices:3619 edges:50148], standard]


