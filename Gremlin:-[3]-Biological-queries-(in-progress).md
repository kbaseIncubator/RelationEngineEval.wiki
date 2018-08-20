SQL
Find a function by name search:  
select from gene_function where name='1-propanol dehydrogenase'   ~2 sec

Gremlin
'1-propanol dehydrogenase'
 g.getVertices('@class','gene_function')._().has('name','1-propanol dehydrogenase').name   ~30 sec

Genes which have this function
g.getVertices('@class','gene_function')._().has('name','1-propanol dehydrogenase').out().count()   ~40sec