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
      	      	      	      	      RETURN	DISTINCT flist  \
                                     ) \
                         RETURN { 'genome': g._key, \
                                      'functions':  LENGTH( glist )  }"

