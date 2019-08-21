Among many information that can be found on the PCP-o-Web dataset, there is the GND information of the professors and different personas available through the [pcp-on-web:gnd](http://purl.org/pcp-on-web/ontology#gnd) property. It can be extracted using the SPARQL query below.

`
SELECT ?gnd WHERE {
    	?s <http://purl.org/pcp-on-web/ontology#gnd> ?gnd.
} 
`

## The GND standardization

However, one main issue is that the GND is not standardized. The Leipzig Catalogus Professorum dataset uses the GND number while the Helmstedt Catalogus Professorum dataset uses the Deutsch National Bibliotek (DNB) GND URL. To overcome this issue, we replace the URL by the GND number. This can be done by extracting the GND number from the URL. The Deutsch National Bibliotek GND URL is a composition of the GND namespace and the number e.g. in the URL https://d-nb.info/gnd/118755951, the GND namespace is https://d-nb.info/gnd and the GND number is 118755951.

## Merging the Datasets

After the standardization, the extraction of the Wikidata, DBpedia and DNB data is straightforward. The DNB data can be extracted by reconstructing the DNB URL using the professor GND number followed by the suffix “/about/lds.”  That’s because although the RDF data describes the GND URL (e.g. https://d-nb.info/gnd/118755951), the data can only be accessed with the “about/lds” suffix addition.

e.g. https://d-nb.info/gnd/118755951/about/lds

Either Wikidata and DBpedia professor instances contain their respective GND URL. In Wikidata, the GND URL is referenced by the property http://www.wikidata.org/prop/direct/P227 and in DBpedia by the property owl:sameAs. Once the GND URL is reconstructed, the data can be extracted from both datasets using a SPARQL query. 

### Wikidata

`
SELECT * WHERE {
    	?s <http://www.wikidata.org/prop/direct/P227> <https://d-nb.info/gnd/118755951>.
}
`


### DBpedia

`
SELECT * WHERE   {
    	?s <http://www.w3.org/2002/07/owl#sameAs> <https://d-nb.info/gnd/118755951>.
} 
`

To perform the extraction from the DNB, Wikidata and DBpedia datasets a lazy-extraction approach was designed. The approach receives a list of GNDs and a SPARQL query template. It performs the instance extraction one by one, therefore lazy-extraction. The aim is to avoid server timeouts and errors by executing simple and fast SPARQL queries. The approach is open-source and is publicly available at [https://github.com/pcp-on-web/scholar.extractor](https://github.com/pcp-on-web/scholar.extractor).

The Wikidata, DNB, and DBpedia extracted data is publicly available at the HTWK project Github page ([https://gitlab.imn.htwk-leipzig.de/emarx/pcp-on-web/tree/master/dataset](https://gitlab.imn.htwk-leipzig.de/emarx/pcp-on-web/tree/master/dataset)). There, users can report issues or subscribe to be notified on updates. It is also possible to query it locally using a KBox local endpoint:

`
Java -jar KBox -kb “http://purl.org/pcp-on-web/dbpedia,http://purl.org/pcp-on-web/wikidata,http://purl.org/pcp-on-web/dnb” -server
`
