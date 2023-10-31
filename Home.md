Welcome to the elasticsearch wiki!




{ "index": { "_index": "index1" } }
{ "name": "abc", "age": 20, "height": 150, "address": "who knows?" }
{ "index": { "_index": "index2" } }
{ "name": "abc", "job": "plumber", "salary": 123 }


curl -X POST 127.0.0.1:9200/_bulk --data-binary @bulk_payload.json

curl -XPUT "127.0.0.1:9200/_transform/test_transform" -d'
{
  "source": {
    "index": ["index1", "index2"],
    "query": {
      "match_all": {}
    }
  },
  "dest": {
    "index": "index3"
  },
  "pivot": {
    "group_by": {
      "name.keyword": {
        "terms": {
          "field": "name.keyword"
        }
      }
    },
    "aggregations": {
      "index1_data": {
        "terms": {
          "field": "_index",
          "size": 1
        },
        "aggregations": {
          "name_max": {
            "max": {
              "field": "age"
            }
          }
        }
      },
      "index2_data": {
        "terms": {
          "field": "_index",
          "size": 1
        },
        "aggregations": {
          "name_max": {
            "max": {
              "field": "salary"
            }
          }
        }
      }
    }
  }
}'


curl -XPOST "127.0.0.1:9200/_transform/test_transform/_start"

curl -XGET "127.0.0.1:9200/_transform/test_transform/_stats?pretty"

curl -XGET "127.0.0.1:9200/index3/_search?pretty"

curl -XGET 127.0.0.1:9200/index3/_mappings?pretty

curl -XPOST "127.0.0.1:9200/_transform/test_transform/_stop"

curl -XDELETE "127.0.0.1:9200/_transform/test_transform"

curl -XDELETE "127.0.0.1:9200/index3"

curl -XGET "127.0.0.1:9200/_cat/nodes?v"


------------------

curl -XPUT "127.0.0.1:9200/_transform/test_transform" -d'
{
  "source": {
    "index": ["index1", "index2"],
    "query": {
      "match_all": {}
    }
  },
  "dest": {
    "index": "index3"
  },
  "pivot": {
    "group_by": {
      "name.keyword": {
        "terms": {
          "field": "name.keyword"
        }
      }
    },
    "aggregations": {
      "index1_data": {
        "terms": {
          "field": "_index",
          "size": 1
        },
        "aggregations": {
          "name": {
            "top_hits": {
              "size": 1,
              "_source": ["name", "age", "height", "address"]
            }
          }
        }
      },
      "index2_data": {
        "terms": {
          "field": "_index",
          "size": 1
        },
        "aggregations": {
          "name": {
            "top_hits": {
              "size": 1,
              "_source": ["name", "job", "salary"]
            }
          }
        }
      }
    }
  }
}'
------------------
{
  "source": {
    "index": ["products", "orders"]
  },
  "dest": {
    "index": "joined_products_orders"
  },
  "pivot": {
    "group_by": {
      "product_id": {
        "terms": {
          "field": "product_id"
        }
      }
    },
    "aggregations": {
      "merged_products": {
        "script": {
          "source": """
            def product = doc['products'];
            def order = doc['orders'];
            def mergedProduct = new HashMap<>();
            mergedProduct.putAll(product);
            mergedProduct.putAll(order);
            return mergedProduct;
          """
        }
      }
    }
  }
}
