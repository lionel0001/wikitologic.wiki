Very deep granularity. See by yourself…


## Official overviews

Gentle overview  
https://www.wikidata.org/wiki/Wikidata:List_of_properties

Top 100  
https://www.wikidata.org/wiki/Wikidata:Database_reports/List_of_properties/Top100

Summary table  
https://www.wikidata.org/wiki/Wikidata:List_of_properties/Summary_table

Complete list  
https://www.wikidata.org/wiki/Wikidata:List_of_properties/all

## Wikidata queries, linked data, SPARQL, etc.
 
Wikidata Sparql Query Tutorial
https://www.youtube.com/watch?v=1jHoUkj_mKw

Check the examples. You can save the results of the query as a JSON.  

Any subclass of human  
https://query.wikidata.org/#SELECT%20%3Fitem%20%3FitemLabel%20%3FlinkTo%20%7B%0A%20%20wd%3AQ5%20wdt%3AP279*%20%3Fitem%0A%20%20OPTIONAL%20%7B%20%3Fitem%20wdt%3AP279%20%3FlinkTo%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7Bbd%3AserviceParam%20wikibase%3Alanguage%20%22en%22%20%7D%0A%7D  

Subclass of museum  
https://query.wikidata.org/#SELECT%20%3Fitem%20%3FitemLabel%20%7B%0A%20%20%3Fitem%20wdt%3AP279*%20wd%3AQ33506%0A%20%20SERVICE%20wikibase%3Alabel%20%7Bbd%3AserviceParam%20wikibase%3Alanguage%20%22en%22%20%7D%0A%7D

Exploring linked data  
https://github.com/wikimedia/wikidata-query-rdf/blob/master/docs/exploring-linked-data.md

## Helpful tools

Wikidata Graph Builder  
https://angryloki.github.io/wikidata-graph-builder/

Wikidata Generic tree  
https://tools.wmflabs.org/wikidata-todo/tree.html

Wikidata property browser  
https://tools.wmflabs.org/hay/propbrowse/

wikidata-properties-dumper – A script to get a JSON file listing wikidata properties ids and their label in a given language   
https://github.com/maxlath/wikidata-properties-dumper