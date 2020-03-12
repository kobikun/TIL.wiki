# Elastic Samples

* nori analize 사용
* dense vector : this feature is supported at 7.6.1 version.

## Docker pull

```
docker pull docker.elastic.co/elasticsearch/elasticsearch:7.6.1
```

## Delete Index

```bash
curl -X DELETE "localhost:9200/my_index?pretty"
```

## Create Index

```bash
curl -X PUT "localhost:9200/my_index?pretty" -H 'Content-Type: application/json' -d'
{
  "settings": {
    "index": {
      "analysis": {
        "tokenizer": {
          "nori_user_dict": {
            "type": "nori_tokenizer",
            "decompound_mode": "mixed",
            "user_dictionary": "userdict_ko.txt"
          }
        },
        "analyzer": {
          "my_analyzer": {
            "type": "custom",
            "tokenizer": "nori_user_dict"
          }
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "my_text" : { "type" : "text", "analyzer" : "my_analyzer"},
      "my_vector" : {"type" : "dense_vector", "dims" : 3 }
    }
  }
}
'
```

## Test Korean Analyze(Nori)

```bash
curl -X GET "localhost:9200/my_index/_analyze?pretty" -H 'Content-Type: application/json' -d'
{
  "analyzer": "my_analyzer",
  "text": "대한민국 마마무 세종시"  
}
'
```

## Put Documents into Elastic

```bash
curl -X PUT "localhost:9200/my_index/_doc/1?pretty" -H 'Content-Type: application/json' -d'
{
  "my_text" : "샘플 텍스트",
  "my_vector" : [0.5, 10, 6],
  "status" : "published"
}
'
curl -X PUT "localhost:9200/my_index/_doc/2?pretty" -H 'Content-Type: application/json' -d'
{
  "my_text" : "대한민국경기도",
  "my_vector" : [-0.5, 10, 10],
  "status" : "published"
}
'
```


## Search dense vector
```bash
curl -X GET "localhost:9200/my_index/_search?pretty" -H 'Content-Type: application/json' -d'
{
  "query": {
    "script_score": {
      "query" : {
        "bool" : {
          "filter" : {
            "term" : {
              "status" : "published" 
            }
          }
        }
      },
      "script": {
        "source": "cosineSimilarity(params.query_vector, \u0027my_vector\u0027) + 1.0", 
        "params": {
          "query_vector": [0.5, 10, 7]  
        }
      }
    }
  }
}
'
```

## Search Query
```bash
curl -X GET "localhost:9200/my_index/_search?pretty" -H 'Content-Type: application/json' -d'
{
  "query": {
    "more_like_this" : {
      "fields" : ["my_text"],
      "like" : "대한경기",
      "min_term_freq" : 1,
      "max_query_terms" : 50,
      "min_doc_freq" : 1
    }
  }
}
'
```

## Reference
* https://www.elastic.co/blog/text-similarity-search-with-vectors-in-elasticsearch
