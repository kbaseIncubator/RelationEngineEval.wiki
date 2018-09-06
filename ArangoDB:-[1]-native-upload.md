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


    docker run -it --net=host -v ~/ArangoDB:/home/user arangodb arangosh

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

create gene function csv for loading, just a short key of form gfNNN  and the gene function (description) as "name".

    awk -F'\t' '{print $3}' genome_gene_function.tsv | sort | uniq | awk '{print "\"gf"NR"\",\""$0"\""}' >gene_functions.csv

(emacs: add "_key","name" header at top)

Load it:

    docker run -it --net=host -v /newmountgraph1/user:/home/user arangodb arangoimp --server.database "test_load" --file /home/user/gene_functions.csv --collection gene_functions --create-collection true --type csv

    source filename:        /home/user/gene_functions.csv
    file type:              csv
    quote:                  "
    separator:              
    threads:                2
    connect timeout:        5
    request timeout:        1200
    ----------------------------------------
    Starting CSV import...
    2018-09-04T12:30:28Z [1] INFO processed 131072 bytes (3%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 262144 bytes (6%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 393216 bytes (9%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 524288 bytes (12%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 655360 bytes (15%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 786432 bytes (18%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 884736 bytes (21%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 1015808 bytes (24%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 1146880 bytes (27%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 1277952 bytes (30%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 1409024 bytes (33%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 1540096 bytes (36%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 1671168 bytes (39%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 1769472 bytes (42%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 1900544 bytes (45%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 2031616 bytes (48%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 2162688 bytes (51%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 2293760 bytes (54%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 2424832 bytes (57%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 2555904 bytes (60%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 2654208 bytes (63%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 2785280 bytes (66%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 2916352 bytes (69%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 3047424 bytes (72%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 3178496 bytes (75%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 3309568 bytes (78%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 3407872 bytes (81%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 3538944 bytes (84%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 3670016 bytes (87%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 3801088 bytes (90%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 3932160 bytes (93%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 4063232 bytes (96%) of input file
    2018-09-04T12:30:28Z [1] INFO processed 4194304 bytes (99%) of input file

    created:          86305
    warnings/errors:  0
    updated/replaced: 0
    ignored:          0
    lines read:       86307

From the time log, not even a second passed.

Do the same for genes now, just use the gene id as key and also make a name field with the same id.

_(discovered that entire genomes are duplicated in the SOLR download - need to dedup those)_

    awk -F'\t' '{print $2}' new_genome_gene_function.tsv | sort | uniq | awk 'BEGIN{print "\"_key\",\"name\""}{print "\""$1"\",\""$1"\""}' > genes.csv

    docker run -it --net=host -v /newmountgraph1/user:/home/user arangodb arangoimp --server.database "test_load" --file /home/user/genes.csv --collection genes --create-collection true --type csv

This took ~14 minutes, 138,371,735 vertices

Lastly the genomes:

    awk -F\t {print $1} genome_gene_function.tsv | sort | uniq | awk BEGIN{print "\"_key\",\"name\""}{print "\""$1"\",\""$1"\""} > genomes.csv

    docker run -it --net=host -v /newmountgraph1/user:/home/user arangodb arangoimp --server.database "test_load" --file /home/user/genomes.csv --collectipn genomes --create-collection true --type csv

   Less than a second.

***

Now the edges.  First genome -> gene - only "_from" and "_to" keys.  Note that these have to be the full id, which means the <collection>/<key> form:

_(decided to remove the genome duplication at the main file)_

    sort --parallel=16 new_genome_gene_function.tsv | uniq >sorted_new_genome_gene_function.tsv

    awk -F"\t" 'BEGIN{print "\"_from\",\"_to\""}{print "\"genomes/"$1"\",\"genes/"$2"\""}' sorted_new_genome_gene_function.tsv > edge_genome_gene.csv

    docker run -it --net=host -v /newmountgraph1/user:/home/user arangodb arangoimp --server.database "test_load" --file /home/user/edge_genome_gene.csv -- collection edges_genome_gene --create-collection true --type csv --create-collection-type edge

~20 min for 138,736,321 edges

To remap the long function names to the gfNNN keys, we use the python script [make_edge_gene_function.py](https://github.com/kbaseIncubator/RelationEngineEval/blob/master/ArangoDB/LearningCurve/make_edge_gene_function.py)

    ./make_edge_gene_function.py > /newmount/user/edge_gene_function.csv

    docker run -it --net=host -v /newmountgraph1/user:/home/user arangodb arangoimp --server.database "test_load" --file /home/user/edge_gene_function.csv  --collection edges_gene_function --create-collection true --type csv --create-collection-type edge

And the load took again about ~20 minutes.

***

In doing query tests, discovered that some gene ids are duplicated (some genomes share same gene ids).   This screws up everything, so I'm regenerating this entire database, with gene ids composed of genome_id:gene_id to ensure uniqueness.  All regenerated data files are prefixed "new_".

