Some useful requests to get started with the APIs

### Wikipedia

Get all the sections within an article  
https://en.wikipedia.org/w/api.php?action=parse&page=annecy&prop=sections

Get parsed text + internal links within a specific section  
https://en.wikipedia.org/w/api.php?action=parse&page=annecy&prop=links|text&section=0

Get all the external links within an article  
https://en.wikipedia.org/w/api.php?action=parse&page=annecy&prop=externallinks

Get the wikibase_item of an article  
https://en.wikipedia.org/w/api.php?action=query&prop=pageprops&ppprop=wikibase_item&titles=Annecy  
https://en.wikipedia.org/w/api.php?action=query&prop=pageprops&ppprop=wikibase_item&titles=Annecy&formatversion=2

Get the size of an article
https://en.wikipedia.org/w/api.php?action=query&titles=Albert%20Einstein&prop=revisions&rvprop=size


==========
### Wikidata

Get the statements from an item  
https://www.wikidata.org/w/api.php?action=wbgetclaims&format=xml&props=value&entity=Q50189

Get the labels of a series of article in English and French  
https://www.wikidata.org/w/api.php?action=wbgetentities&props=labels&format=xml&languages=en|fr&ids=Q50189|Q544|Q3241540|Q185969|Q715269|Q27527

Get the description of a property  
https://www.wikidata.org/wiki/Property:P214

Querying if Annecy (Q50189) has the country property (P17)  
https://www.wikidata.org/w/api.php?action=wbgetclaims&entity=Q50189&property=P17 

Get the freebase identifier  
https://www.wikidata.org/wiki/Property:P646  
https://www.freebase.com/m/02jsr9