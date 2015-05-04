### Address
* GET /ingredients - pobiera całą hierarchie
* GET /ingredients?id=1&id=2 - pobiera hierarchie rozpoczynając od węzłów 1 i 2

### Response-Body
```json
[  
  {  
    "id":1,
    "name":"Jajka",
    "iconUrl":"/images/ingredients/noImage.png"
  },
  {  
    "id":2,
    "name":"Warzywa",
    "iconUrl":"/images/ingredients/noImage.png",
    "ingredients":[  
      {  
        "id":3,
        "name":"Marchewka",
        "iconUrl":"/images/ingredients/noImage.png"
      },
      {  
        "id":4,
        "name":"Sałata lodowa",
        "iconUrl":"/images/ingredients/noImage.png"
      },
      {  
        "id":5,
        "name":"Rzodkiewka",
        "iconUrl":"/images/ingredients/noImage.png"
      }
    ]
  },
  {  
    "id":6,
    "name":"Mięso",
    "iconUrl":"/images/ingredients/noImage.png",
    "ingredients":[  
      {  
        "id":7,
        "name":"Kiełbasy",
        "iconUrl":"/images/ingredients/noImage.png",
        "ingredients":[  
          {  
            "id":8,
            "name":"Kiełbasa śląska",
            "iconUrl":"/images/ingredients/noImage.png"
          },
          {  
            "id":9,
            "name":"Kiełbasa podwawelska",
            "iconUrl":"/images/ingredients/noImage.png"
          }
        ]
      },
      {  
        "id":10,
        "name":"Łosoś",
        "iconUrl":"/images/ingredients/noImage.png"
      },
      {  
        "id":11,
        "name":"Szynka wiejska",
        "iconUrl":"/images/ingredients/noImage.png"
      }
    ]
  }
]
```