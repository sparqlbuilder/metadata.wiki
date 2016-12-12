# SPARQL Builder Metadata

The SPARQL Builder Metadata crawler accesses a SPARQL Endpoint and crawl it to generate a RDF data profile called SPARQL Builder Metadata.

## How to run the crawler

Usage: java org.sparqlbuilder.metadata.crawler.sparql.RDFsCrawler [options]  
　　　　  [options]  
　　　　       1. to print a list of graphURIs
  　　　               -g _endpointURL_  
　　　　　     2. to crawl whole data in the endpoint
　　　　　　            -ac _endpointURL_ _crawlName_ _outputFileName_  
　　　　　     3. to crawl the specified graph in the endpoint  
	               -gc _endpointURL_ _crawlName_ _graphURI_ _outputFileName_  



