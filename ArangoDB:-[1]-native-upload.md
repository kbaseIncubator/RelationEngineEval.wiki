Using the same genome/gene/function file used for OrientDB test load.   This makes use of arangoimp and arangosh.

Here's the arangosh (javascript) script that creates the database and collections

    more setup_test_load.arangosh
    print( "creating database test_load" )
    db._createDatabase( "test_load" )
    db._useDatabase( "test_load" )

    print( "creating collection genomes" )
    db._create( "genomes" )

    print( "creating collection genes" )
    db._create( "genes" )

    print( "creating colleciton gene_functions" )
    db._create( "gene_functions" )

running the script

    docker run -it --net=host -v ~/ArangoDB:/home/user arangodb arangosh --javascript.execute /home/user/setup_test_load.arangosh

checking

# checking it:

    docker run -it --net=host -v ~/ArangoDB:/home/mccorkle arangodb arangosh

    127.0.0.1:8529@_system> db._useDatabase("test_load")
    true

    127.0.0.1:8529@test_load> db._collections()
    [ 
      [ArangoCollection 9336140, "_appbundles" (type document, status loaded)], 
      [ArangoCollection 9336138, "_apps" (type document, status loaded)], 
      [ArangoCollection 9336130, "_aqlfunctions" (type document, status loaded)], 
      [ArangoCollection 9336132, "_frontend" (type document, status loaded)], 
      [ArangoCollection 9336113, "_graphs" (type document, status loaded)], 
      [ArangoCollection 9336136, "_jobs" (type document, status loaded)], 
      [ArangoCollection 9336115, "_modules" (type document, status loaded)], 
      [ArangoCollection 9336134, "_queues" (type document, status loaded)], 
      [ArangoCollection 9336117, "_routing" (type document, status loaded)], 
      [ArangoCollection 9336154, "gene_functions" (type document, status loaded)], 
      [ArangoCollection 9336148, "genes" (type document, status loaded)], 
      [ArangoCollection 9336142, "genomes" (type document, status loaded)] 
    ]

(actually its not even necessary to pre-create the genomes, genes and gene_functions, since arangoimp gives you that option)

create gene function csv for loading

    awk -F'\t' '{print $3}' genome_gene_function.tsv | sort | uniq | awk '{print "\"gf"NR"\",\""$0"\""}' >gene_functions.csv

(emacs: add "_key","name" header at top)

Load it:

    docker run -it --net=host -v /newmountgraph1/mccorkle:/home/mccorkle arangodb arangoimp --server.database "test_load" --file /home/mccorkle/gene_functions.csv --collection gene_functions --create-collection true --type csv

