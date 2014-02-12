
### Reconciliation with Refine protocol

Possible multiple query:

```
http://reconcile.freebaseapps.com/reconcile?queries={ "q0" : {     "query" : "Ford Taurus",     "limit" : 3,     "type" : "/automotive/model",     "type_strict" : "any",     "properties" : [       { "p" : "year", "v" : 2009 },       { "pid" : "/automotive/model/make" , "v" : { "id" : "/en/ford" } }     ] }, "q1" : { "query" : "bar" } }
```

_queries_ parameter in a nice format:

```
{
   "q0":{
      "query":"Ford Taurus",
      "limit":3,
      "type":"/automotive/model",
      "type_strict":"any",
      "properties":[
         {
            "p":"year",
            "v":2009
         },
         {
            "pid":"/automotive/model/make",
            "v":{
               "id":"/en/ford"
            }
         }
      ]
   },
   "q1":{
      "query":"bar"
   }
}
```

Answer: 

```
{
  "q0" : {
    "result" : [
      {
        "id" : "/m/014_d3",
        "name" : "Ford Taurus",
        "type" : [
          {
            "id" : "/common/topic",
            "name" : "Topic"
          },
          {
            "id" : "/automotive/model",
            "name" : "Automobile Model"
          },
          {
            "id" : "/base/ovguide/topic",
            "name" : "Topic"
          },
          {
            "id" : "/base/cars_refactor/model",
            "name" : "Model"
          }
        ],
        "notable" : [
          {
            "id" : "/automotive/model",
            "name" : "Automobile Model"
          }
        ],
        "score" : 2.4281224,
        "match" : false
      },
      {
        "id" : "/m/0275mp",
        "name" : "Ford Five Hundred",
        "type" : [
          {
            "id" : "/common/topic",
            "name" : "Topic"
          },
          {
            "id" : "/automotive/model",
            "name" : "Automobile Model"
          },
          {
            "id" : "/base/ovguide/topic",
            "name" : "Topic"
          },
          {
            "id" : "/base/cars_refactor/model",
            "name" : "Model"
          }
        ],
        "notable" : [
          {
            "id" : "/m/021mp2",
            "name" : "Sedan"
          }
        ],
        "score" : 9.808981E-4,
        "match" : false
      },
      {
        "id" : "/m/0403m49",
        "name" : "Ford Taurus SHO",
        "type" : [
          {
            "id" : "/common/topic",
            "name" : "Topic"
          },
          {
            "id" : "/automotive/model",
            "name" : "Automobile Model"
          },
          {
            "id" : "/base/cars_refactor/model",
            "name" : "Model"
          }
        ],
        "notable" : [
          {
            "id" : "/automotive/model",
            "name" : "Automobile Model"
          }
        ],
        "score" : 1.36315155E-6,
        "match" : false
      }
    ]
  },
  "q1" : {
    "result" : [
      {
        "id" : "/m/0h3xdcp",
        "name" : "Bár",
        "type" : [
          {
            "id" : "/common/topic",
            "name" : "Topic"
          },
          {
            "id" : "/tv/tv_program",
            "name" : "TV Program"
          }
        ],
        "notable" : [],
        "score" : 4.7746744,
        "match" : false
      },
      {
        "id" : "/m/07sm5yh",
        "name" : "BAR",
        "type" : [
          {
            "id" : "/base/wordnet/word",
            "name" : "word"
          }
        ],
        "notable" : [],
        "score" : 1.9763323,
        "match" : false
      },
      {
        "id" : "/m/02vjrgz",
        "name" : "bar",
        "type" : [
          {
            "id" : "/type/property",
            "name" : "Property"
          }
        ],
        "notable" : [],
        "score" : 1.9321159,
        "match" : false
      }
    ]
  },
  "duration" : 203
}
```