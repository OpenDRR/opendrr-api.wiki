## Test dataset

* [Geopackage](https://www.github.com/OpenDRR/data/raw/main/assets/data/bc/multi_hazard_threat/nhsl_hazard_threat_all_indicators_s_bc.gpkg)

* [OGC API Features](https://geo-api.dev.riskprofiler.ca/collections/nhsl_hazard_threat_all_indicators_s)

## Sample queries

*Note: these samples are written in Elasticsearch query syntax*

### Comparison

#### Range

```
{  
    "query": {    
        "range": {      
            "properties.MHn_Intensity": {        
                "gte": 0.59,        
                "lte": 0.60      
            }   
        }  
    }
}
```

```
{  
    "query": {    
        "range": {      
            "properties.MHn_Intensity": {        
                "gte": 0.59    
            }   
        }  
    }
}
```

#### Equal
```
{  
    "query": {    
        "match": {      
            "properties.MHt_Concrete" : 4.0    
        }  
    }
}
```

### Logical (AND, OR)

#### AND (WFi > 2000 AND CYt_Bldgs > 200)

```
{
  "query": {
    "bool" : {
      "must" : {
        "range": {      
            "properties.WFi": { "gt": 2000 }
        }
      },
      "must_not" : {
        "range" : {
          "properties.CYt_Bldgs" : { "lte" : 200 }
        }
      }
    }
  }
}
```

#### OR 

Identify all the places where at least considerable building damage could occur, considering earthquake, flood, fire or cyclone.

Eqt_PGAt > 0.18 OR FLt_500 > 1.0 OR WFi > 2000 OR CYi_500 > 154

```
{
  "query": {
    "query_string": {
      "query": "(properties.Eqt_PGAt > 0.18) OR (properties.FLt_500 > 1.0) OR (properties.WFi > 2000) OR (properties.CYi_500 > 154)"
    }
  }
}
```

### Spatial

#### Nearest
```
{
  "query": {
    "geo_shape": {
      "geometry": {
        "shape": {
          "type": "circle",
          "radius": "20km",
          "coordinates": [ -118, 49 ]
        }
      }
    }
  }
}
```

#### Bounding Box

```
{
  "query": {
    "bool": {
      "must": {
        "match_all": {}
      },
      "filter": {
        "geo_shape": {
          "geometry": {
            "shape": {
              "type": "envelope",
              "coordinates": [ [ -118.7, 50 ], [ -118.4, 49.9 ] ]
            },
            "relation": "intersects"
          }
        }
      }
    }
  }
}
```

