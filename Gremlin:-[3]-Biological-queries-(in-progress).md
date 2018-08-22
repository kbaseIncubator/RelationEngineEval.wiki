
SQL
Find a function by name search:  
select from gene_function where name='1-propanol dehydrogenase'   ~2 sec

Gremlin
'1-propanol dehydrogenase'
 g.getVertices('@class','gene_function')._().has('name','1-propanol dehydrogenase').name   ~30 sec

Genes which have this function
g.getVertices('@class','gene_function')._().has('name','1-propanol dehydrogenase').out().count()   ~40sec

All genes of all genomes which have a gene of this function.
g.getVertices('@class','gene_function')._().has('name','1-propanol dehydrogenase').out().out().in().count()
==>352610
  ~ couple of minutes


***

This script counts the number of functions represented by those genomes which contain a gene of function '1-propanol dehydrogenase'

    print( "hai")
    g = new OrientGraph( "remote:localhost:2525/orientdb/databases/test_load")
    print( "got g")

    targfunc = '1-propanol dehydrogenase'

    print( "number of genes	which have function" + targfunc + ":")
    g.getVertices('@class','gene_function')._().has('name', targfunc).out().count()

    // print( "how many genes of all genomes which have a gene of this function")
    // g.getVertices('@class','gene_function')._().has('name', targfunc).out().out().in().count()

    print( "how many gene_functions of all genomes which have a gene of function" + targfunc + ":")
    g.getVertices('@class','gene_function')._().has('name', targfunc).out().out().in().in().dedup().count()

    print( "kthxbye" )

and takes about 6 minutes to complete

    gremlin> load test.grem
    hai==>null
    ==>orientgraph[remote:localhost:2525/orientdb/databases/test_load]
    got g==>null
    ==>1-propanol dehydrogenase
    number of genes which have function1-propanol dehydrogenase:==>null
    ==>62
    ==>true
    ==>true
    how many gene_functions of all genomes which have a gene of function1-propanol dehydrogenase:==>null
    ==>6889
    kthxbye==>null





