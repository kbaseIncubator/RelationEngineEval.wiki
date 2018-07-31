Trying some minimal, potentially biologically relevant queries with ~5.5 million genes:

The graph vertices can have arbitrary field - value pairs, and there’s no enforcement of regularity on them.  _And_ it looks like they are not indexed
I uniformly put in  name=‘kbase_gene_id’ in every gene, but when I search on that column, it takes a while - I think its doing a scan of all records

_Searching for a specific name:_

    select expand( in() ) from gene where name='NR45_RS00065'
    +----+--------+----------+-----------------------------------------+---------------------------------------------------------------------------------+
    |#   |@RID    |@CLASS    |name                                     |out_has_this_function                                                          |
    +----+--------+----------+-----------------------------------------+---------------------------------------------------------------------------------+
    |0   |#141:306|gene_fu...|binding-protein-dependent maltose/mann...|[#201:13916,#201:14339,#201:19919,#201:27624,#201:31346,#201:34577,#201:38149,...|
    +----+--------+----------+-----------------------------------------+---------------------------------------------------------------------------------+
    1 item(s) found. Query executed in 52.0 sec(s).


Just searching for the gene vertex by name is what takes so long

    orientdb {db=test_load}> select * from gene where name='NR45_RS00065'
    +----+-----+------+------------+--------------+--------------------+
    |#   |@RID |@CLASS|name        |out_resides_in|in_has_this_function|
    +----+-----+------+------------+--------------+--------------------+
    |0   |#85:0|gene  |NR45_RS00065|[#181:0]      |[#213:0]            |
    +----+-----+------+------------+--------------+--------------------+
    1 item(s) found. Query executed in 56.313 sec(s).

Interestingly, this query 

    select from gene where @RID='#85:0'

takes _just_ as long as a name search, _but_

    select from #85:0

is instantaneous.

My working hypothesis is that the record ids (RIDs) and connections between them are indexed, but nothing else.

If we want to have fast queries that involve other fields besides the connections, we may want to incorporate the other data models offered by the system
like the document models

