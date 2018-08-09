
### 1. Embedded SQL commands

    using a subset of genome/gene/function data provided by Dan

    10,000 genes took 10 minutes to load (with genomes, functions, edges), only two genomes (not even that)

    clearly this won't work. 

    [python script here](https://github.com/kbaseIncubator/RelationEngineEval/blob/master/OrientDB/LearningCurve/sql_loader.py)
***

Okay I think I see one of the problems with that method already. In creating edges from function to gene and from genes to genome I was following the intro. example which uses subselects to get the record ids (RIDs) for the endpoints, ie

        do_sql( "CREATE EDGE resides_in FROM (SELECT FROM gene WHERE name = '{0}') TO (SELECT FROM genome WHERE name = '{1}')"                             
            .format( gene, genome )   )

When I completely removed the edge creation commands from the python script, it burned through loading of the vertices for ~60,000 genes in like 15 seconds or so. So the two subselects for each edge (for two edges) was slowing it way down.

I think I can obtain the vertex RIDs directly from the create vertex command returns, and since I handle all the vertices and edges for each gene in one step, this should help a lot.

Reworked the sql loader to capture RIDs from the CREATE VERTEX command and use those in the CREATE EDGE commands.  Runs about an order of magnitude faster, ~500,000 genes (~80 genomes) in ~35-40 minutes.

[here's the modified script](https://github.com/kbaseIncubator/RelationEngineEval/blob/master/OrientDB/LearningCurve/sql_loader.py)

***

Moving onto batching comands..

[Batch commands](https://orientdb.com/docs/2.1.x/SQL-batch.html) posed a small challenge in that RIDs are captured via the _let_ command, ie

    let genome_rid = CREATE VERTEX genome SET name = ...
    let gene_rid = CREATE VERTEX gene SET name = ...
    CREATE EDGE resides_in FROM $gene_rid TO $genome_rid

In particular, the lifetime/scope of the variables genome_rid and gene_rid is limited to the batch script.   This means we need to be careful where the end-of-script break occurs in a stream, but more importantly the same genome record will be used for several thousand genes.   There are ~200 million genes and 37,000 genomes.  Furthermore there are ~86,000 functions, assigned to the genes.   It was decided to preload genomes and functions via direct sql so that the python script could capture the RIDs in dictionaries so that the appropriate values could be passed in the batch scripts.

Here's the [batch_loader.py](https://github.com/kbaseIncubator/RelationEngineEval/blob/master/OrientDB/LearningCurve/batch_loader.py) script

The script runs faster than the previous SQL non-batch script - it takes about 2 and a half minutes to load the genome and function tables, and ~12 minutes to load 1 million genes and the associated edges.   Unfortunately the loader exited after approximately 5.5 million genes.   Investigating now this now ...

***

Looks like the docker image was using local container storage for the database, so I surmise I was running into the 10Gb container limit.

got the orientdb 2.2 docker image to mount an external drive for the databases

    #!/bin/csh

    set ext=/newmount/orientdb_2_2
    set cont=/orientdb

    docker run -d --name orientdb2_2_35 -p 2525:2424 -p 2580:2480 \
           -v $ext/databases:$cont/databases \
           -v $ext/backup:$cont/backup \
           -e ORIENTDB_ROOT_PASSWORD=root \
           orientdb:2.2.35

Now the batch loader is running, and seems to be running about half as fast, roughly 20 minutes for the first million genes.

... and again, program exited with no error message at 5,429,244 genes.   Ran for about two hours.

Maybe there's a syntax error (bad character in one of the gene names) or maybe some other resource is being exceeded. 

Found the problem - batch script was using the truncated file which contained only that number of genes.  Fixed and re-running...

(5.5 million genes took up 2.7 Gb in the disk)

Fixed - after ~ 3hours the count is up to ~10 million genes

_Update_  after ~22 hours, the count is ~67 million genes, about 1/3 of the ~200 million total.   The database size on the disk is 34 Gb.  Assuming linear scaling, these three columns: gene, genome, function and their connections will take up ~100 Gb.

_Update_  load completed successfully.  I was wrong about the total input count - its ~139 million, not ~200 million.

    wc -l genome_gene_function.tsv
    138736321 genome_gene_function.tsv

compare

    orientdb {db=test_load}> select count(*) from gene

    +----+---------+
    |#   |count    |
    +----+---------+
    |0   |138736310|
    +----+---------+

database file size is 65 Gb


### 2. db_load()

### 3  Clusters

### 4. This seems like a hack but might be useful:

    [GraphDB exports a database for reloading in a compressed JSON format](https://orientdb.com/docs/2.2.x/Export-Format.html).  It might be possible to create such a file outside the database for importing.