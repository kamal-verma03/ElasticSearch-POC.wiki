Welcome to the ElasticSearch-POC wiki!

### Pre-requisite:

1) Elasticsearch version 1.7.3 should be installed.
2) Java version 1.7.80 or above should be installed.
3) Project should be imported from https://github.com/kamal-verma03/ElasticSearch-POC.wiki.git to any IDE.


### Steps to execute the code:

1) Create elasticsearch mapping using POST request through any rest client.

           a) POST uri: http://localhost:9200/companies/

           b) Request body should be copied from mappings.json file under src\main\resources\mappings.

2) Execute AddCompaniesTest Junit test to add dummy companies name.

3) Now, start server and check autocomplete feature.

