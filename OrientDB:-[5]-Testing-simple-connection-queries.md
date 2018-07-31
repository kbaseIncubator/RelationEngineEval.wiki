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

another query:  
_What other genes have the same function as NR45_RS00065?_

this is super-fast:

    orientdb {db=test_load}> select expand( in().out() ) from #85:0
    +----+----------+------+-------------+--------------+--------------------+
    |#   |@RID      |@CLASS|name         |out_resides_in|in_has_this_function|
    +----+----------+------+-------------+--------------+--------------------+
    |0   |#97:14434 |gene  |NQ94_RS21190 |[#193:14434]  |[#201:13916]        |
    |1   |#79:14887 |gene  |NQ93_RS10480 |[#175:14887]  |[#201:14339]        |
    |2   |#96:20633 |gene  |NQ83_RS27210 |[#192:20633]  |[#201:19919]        |
    |3   |#96:28629 |gene  |NQ64_RS30220 |[#192:28629]  |[#201:27624]        |
    |4   |#100:32484|gene  |NQ23_RS14365 |[#196:32484]  |[#201:31346]        |
    |5   |#74:35835 |gene  |NQ76_RS05625 |[#170:35835]  |[#201:34577]        |
    |6   |#94:39518 |gene  |NS80_RS28930 |[#190:39518]  |[#201:38149]        |
    |7   |#103:41674|gene  |NS89_RS13225 |[#199:41674]  |[#201:40234]        |
    |8   |#91:48056 |gene  |NT76_RS27630 |[#187:48056]  |[#201:46398]        |
    |9   |#87:49088 |gene  |NT08_RS31820 |[#183:49088]  |[#201:47401]        |
    |10  |#91:56464 |gene  |NT30_RS23945 |[#187:56464]  |[#201:54550]        |
    |11  |#98:59433 |gene  |ADD71_RS31610|[#194:59433]  |[#201:57320]        |
    |12  |#79:60022 |gene  |ADD61_RS03990|[#175:60022]  |[#201:57851]        |
    |13  |#101:97036|gene  |NR70_RS16585 |[#197:97036]  |[#201:93344]        |
    |14  |#76:99703 |gene  |CH80_RS07735 |[#172:99703]  |[#201:95918]        |
    |15  |#75:101253|gene  |NS45_RS29245 |[#171:101253] |[#201:97412]        |
    |16  |#74:121002|gene  |AL732_RS18640|[#170:121002] |[#201:116369]       |
    |17  |#78:124411|gene  |AL721_RS19670|[#174:124411] |[#201:119642]       |
    |18  |#76:132244|gene  |AFI16_RS09735|[#172:132244] |[#201:127123]       |
    |19  |#78:134298|gene  |AFI46_RS07720|[#174:134298] |[#201:129097]       |
    +----+----------+------+-------------+--------------+--------------------+
    LIMIT EXCEEDED: resultset contains more items not displayed (limit=20)
    20 item(s) found. Query executed in 0.011 sec(s).

