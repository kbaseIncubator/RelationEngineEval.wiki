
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


***

Decided to try doing the query directly on the three-column file of genome/gene/gene_function that was the source for loading.   

    ./p1.py > targ_genomes.list
    wc -l targ_genomes.list  
    62

Set of all functions represented by the target genomes ran for a few minutes

    ./filt.py | sort | uniq > in_set.list

The complement set (all functions of all genes _not_ in the target set took the longest, maybe 15-20 minutes

    > ./filt.py | sort | uniq > out_set.list
    > wc -l out_set.list 

Last step is the subtraction of the 2nd (complement) set from the first.  Ran instantanously

    > ./subtr.py
    here we go
    1-propanol dehydrogenase
    class A beta-lactamase LEN-8
    class A broad-spectrum beta-lactamase OKP-B-23
    class A broad-spectrum beta-lactamase SHV-14
    class A broad-spectrum beta-lactamase SHV-62
    class A broad-spectrum beta-lactamase SHV-80
    class A extended-spectrum beta-lactamase CTX-M-63
    class A extended-spectrum beta-lactamase OXY-2-8
    DNA replication protein RepA
    L-rhamnose-proton symporter
    lrp/AsnC family transcriptional regulator\, leucine-responsive regulatory protein
    myo-inositol catabolism protein IolH
    peptidase C47
    phage lambda integrase
    PHD family toxin-antitoxin system
    propanediol utilization protein PduJ
    PTS phosphoenolpyruvate-dependent enzyme IIA component
    Putative ion-channel protein
    tat-targeted selenate reductase subunit YnfE
    traT complement resistance domain protein

Python helper scripts p1.py, filt.py and substr.py found here:
https://github.com/kbaseIncubator/RelationEngineEval/tree/master/non-DB_query_implementations