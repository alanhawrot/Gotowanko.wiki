### Address: 
`PUT http://localhost:8080/add_recipe`

### Headers:
Content-Type: multipart/mixed; boundary=edt7Tfrdusa7r3lNQc79vXuhIIMlatb7PQg7Vp
### Request-Body:
--edt7Tfrdusa7r3lNQc79vXuhIIMlatb7PQg7Vp
Content-Disposition: form-data; name="meta-data"

Content-Type: application/json; charset=UTF-8

Content-Transfer-Encoding: 8bit

{ "name" : "jajaecznica",
   "description"  : "Potrawa z jajek.",
   "cards" : [ 
     { "cardNumber" : 1,
       "title" : "Przygotowanie cebulki",
       "description" : "Na patelnie dodajemy 10g masła, rozpuszczamy na małym ogniu. Drobno pokrojoną cebulkę dodajemy, smażymy na złocisto.",
       "ingredients" : [ 
         {"ingredientId" : 1,
          "ingredientUnitId" : 1, 
          "ingredientAmount": 10 } ] 
     } 
   ]
}
--edt7Tfrdusa7r3lNQc79vXuhIIMlatb7PQg7Vp

Content-Disposition: form-data; name="file-data"; filename="file.properties"

Content-Type: text/xml

Content-Transfer-Encoding: 8bit

... File Data ...
--edt7Tfrdusa7r3lNQc79vXuhIIMlatb7PQg7Vp--

### Opis:
brak
