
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