
1. SQL 

    using a subset of genome/gene/function data provided by Dan

    10,000 genes took 10 minutes to load (with genomes, functions, edges), only two genomes (not even that)

    clearly this won't work. 
    
2. db_load()
3. This seems like a hack but might be useful:

    [GraphDB exports a database for reloading in a compressed JSON format](https://orientdb.com/docs/2.2.x/Export-Format.html).  It might be possible to create such a file outside the database for importing.