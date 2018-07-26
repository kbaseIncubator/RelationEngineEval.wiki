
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

### 2. db_load()

### 3  Clusters

### 4. This seems like a hack but might be useful:

    [GraphDB exports a database for reloading in a compressed JSON format](https://orientdb.com/docs/2.2.x/Export-Format.html).  It might be possible to create such a file outside the database for importing.