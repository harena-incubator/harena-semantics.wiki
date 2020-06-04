In order to enable exact match on solr it is necessary change the type field to be matched:

* Edit the field type `text_lr`<sup>1</sup>, through the schema API [https://lucene.apache.org/solr/guide/6_6/schema-api.html](https://lucene.apache.org/solr/guide/6_6/schema-api.html). To achieve such work, the harena-asm's postman has a client end point `POST replace field type`<sup>2</sup>.
> <sup>1</sup> or create a new one

> <sup>2</sup> this endpoint only edit a such field, to create a new one is necessary to create another endpoint
* To step 1 work, it is necessary to load extra libs to the collection core. It is achieved by adding the following code to the file `data/{SOLR_CORE}/conf/solrconfig.xml`:

```<lib dir="/opt/solr-8.5.0/contrib/analysis-extras/lucene-libs/" />  <lib dir="/opt/solr-8.5.0/contrib/analysis-extras/lib/" />```

* Reindex the documents



