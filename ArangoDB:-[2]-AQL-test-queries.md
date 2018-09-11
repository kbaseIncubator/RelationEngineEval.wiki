Building towards a query comparing shared and different gene functions between two sets of genomes (perhaps obtained from taxonomy cuts or something)

First step: trying to get counts of unique functions for genomes (lots of repeated functions, like "hypothetical protein"s etc).   I had to go through some contortions to get this to work - probably need to learn more to do it "correctly" in AQL.  AQL has a "RETURN DISTINCT" command but this requires a "DISTINCT" to be applied to the results of the innermost FOR loop in the query.  I could not find a way to do that. 

When collecting from nested loops, the default result is to include _each_ object from each loop.  I needed to remove everything except the function name, and that was accomplished by using a LET var = ... and then specifically using the variable name in the COLLECT KEEP clause.  That still returns EVERY occurrence found, including multiples, so my kludge was to apply the built-in function UNION_DISTINCT().   This isn't a big worry because many of the set operations which will be used to look at and count shared functions within and between genome sets automatically apply a "distinct" operation.

In this example (using arangosh to run the AQL) the first query counts every occurrence - essentially a gene count.  

    print( "Hai" );

    db._useDatabase( "test_load" );

    x = db._query( "FOR g IN genomes \
    		    FILTER g._key in ['GCF_000964405.1', 'GCF_000164395.1'] \
		    FOR a IN  OUTBOUND g edges_genome_gene \
                        FOR f in OUTBOUND a edges_gene_function \
			    COLLECT genome = g._key WITH COUNT INTO num_functions \
			    RETURN { 'genome': genome, \
                                     'num_functions': num_functions }"
                 );
    print( "this is function counts:" );
    print( x );

    x = db._query( "FOR g IN genomes \
		        FILTER g._key in ['GCF_000964405.1', 'GCF_000164395.1'] \
		        FOR a IN  OUTBOUND g edges_genome_gene \
                            FOR f in OUTBOUND a edges_gene_function \
      	      	      	        LET fname = f.name \
			        COLLECT genome = g._key INTO functions KEEP fname \
			        RETURN { 'genome': genome, \
                                         'functions': LENGTH(UNION_DISTINCT( functions, functions ) ) }"
                 );
    print( "this is unique function counts:" );
    print( x );

This takes about a second to run: 

    docker run -it --net=host -v ~/ArangoDB:/home/user arangodb arangosh --server.password *** --javascript.execute /home/user/test5.arangosh

    Hai
    this is function counts:
    [object ArangoQueryCursor, count: 2, cached: false, hasMore: false]


    [ 
      { 
        "genome" : "GCF_000164395.1", 
        "num_functions" : 3082 
      }, 
      { 
        "genome" : "GCF_000964405.1", 
        "num_functions" : 3293 
      } 
    ]


    this is functions:
    [object ArangoQueryCursor, count: 2, cached: false, hasMore: false]


    [ 
      { 
        "genome" : "GCF_000164395.1", 
        "functions" : 1413 
      }, 
      { 
        "genome" : "GCF_000964405.1", 
        "functions" : 1439 
      } 
    ]


The results check with "unix" 

    awk -F'\t' '$1 == "GCF_000964405.1" {print $3}' /newmountgraph1/user/genome_gene_function.tsv | sort | uniq | wc -l
    1439

which takes **30 seconds** to run.  ArangoDB is definitely superior in speed here, for this relatively large data set.


Okay, worked out another way to do this that doesn't use COLLECT but does use RETURN DISTINCT in subqueries, with results captured in variables:

    x = db._query( "FOR g IN genomes \
                         FILTER g._key in ['GCF_000964405.1', 'GCF_000164395.1'] \
                         LET glist = (FOR a IN  OUTBOUND g edges_genome_gene \
                                      LET flist = (FOR f in OUTBOUND a edges_gene_function \
      	      	  	                           RETURN  f.name ) \
      	      	      	      	      RETURN DISTINCT flist  \
                                     ) \
                         RETURN { 'genome': g._key, \
                                      'functions':  LENGTH( glist )  }"


***

Query:  given two sets of genomes from different taxonomic branches, report the number of shared functions intra-set and differences intra set.   Counts of functions only.


    print( "shared / differences test" );

    db._useDatabase( "test_load" );

    x = db._query( "LET set1 = ['GCF_000964405.1', 'GCF_000164395.1', 'GCF_001645805.1', 'GCF_001645815.1', 'GCF_001938745.1', 'GCF_001938755.1', 'GCF_001938835.1']  \
                                                                                                                                                                      \
                    LET set2 = [ 'GCF_000428025.1', 'GCF_000287455.1', 'GCF_900108935.1', 'GCF_001050915.1', 'GCF_900107055.1', 'GCF_000218265.1', 'GCF_000968555.1', \
                                                     'GCF_000375585.1', 'GCF_000287555.1', 'GCF_000304415.1', 'GCF_000147795.2', 'GCF_000236945.1', 'GCF_000287575.1', 'GCF_000320385.2', \
                                                     'GCF_000419645.1', 'GCF_000147775.2', 'GCF_000427485.1', 'GCF_000287435.1', 'GCF_000287495.1', 'GCF_000287375.1', 'GCF_000006965.1', \
                                                     'GCF_000287475.1', 'GCF_000287515.2', 'GCF_000428005.1', 'GCF_000473425.1', 'GCF_000427745.1', 'GCF_000747295.1', 'GCF_000473405.1', \
                                                     'GCF_000346065.1', 'GCF_000287535.1', 'GCF_000427585.1', 'GCF_000510665.1', 'GCF_000018545.1', 'GCF_000265205.3', 'GCF_000219415.2', \
                                                     'GCF_000261965.1', 'GCF_000261945.1', 'GCF_000261925.1', 'GCF_000261885.1', 'GCF_000261845.1', 'GCF_000261905.1', 'GCF_000283895.1', \
                                                     'GCF_001461695.1', 'GCF_000261865.1'  ] \
                                                                                                                                                                      \
                    LET g1 = ( FOR g IN genomes \
                                          FILTER g._key in set1 \
                                          LET glist = (FOR a IN  OUTBOUND g edges_genome_gene \
                                                      LET flist = (FOR f in OUTBOUND a edges_gene_function \
                                                                   RETURN  f.name ) \
                                                        RETURN DISTINCT flist  \
                                                     ) \
                                          RETURN FLATTEN( glist ) )\
                    LET g2 = (FOR h IN genomes \
                                  FILTER h._key in set2 \
                                  LET hlist = (FOR b IN  OUTBOUND h edges_genome_gene \
                                               LET flist2 = (FOR e in OUTBOUND b edges_gene_function \
                                                              RETURN  e.name ) \
                                                        RETURN DISTINCT flist2  \
                                             ) \
                                   RETURN FLATTEN( hlist ) ) \
                     LET g1common = APPLY( \"INTERSECTION\", g1 ) \
                     LET g2common = APPLY( \"INTERSECTION\", g2 ) \
                     LET g1common_notg2common = MINUS( g1common, g2common ) \
                     LET g1common_nog2atall = MINUS( g1common, FLATTEN( g2 ) ) \
                     LET g2common_notg1common = MINUS( g2common, g1common ) \
                     LET g2common_nog1atall = MINUS( g2common, FLATTEN( g1 ) ) \
                     RETURN { 'g1': LENGTH( UNIQUE( FLATTEN( g1 ) ) ), \
                              'g1 common': LENGTH( g1common ), \
                              'g1 common but not g2 common': LENGTH( g1common_notg2common ), \
                              'g1 common with no g2 at all': LENGTH( g1common_nog2atall ), \
                              'g2': LENGTH( UNIQUE( FLATTEN( g2 ) ) ), \
                              'g2 common': LENGTH( g2common ), \
                              'g2 common but not g1 common': LENGTH( g2common_notg1common ), \
                              'g2 common with no g1 at all': LENGTH( g2common_nog1atall ) \
                            }"
                );
    print( x );

This took 6 six seconds:

    shared / differences test
    this is functions:
    [object ArangoQueryCursor, count: 1, cached: false, hasMore: false]


    [ 
      { 
        "g1" : 1942, 
        "g1 common" : 942, 
        "g1 common but not g2 common" : 734, 
        "g1 common with no g2 at all" : 118, 
        "g2" : 7302, 
        "g2 common" : 326, 
        "g2 common but not g1 common" : 118, 
        "g2 common with no g1 at all" : 75 
      } 
    ]


