# Categories

**Obtener todas las categorías**  
`GET /api/categories`  
Body Response:  
```json  
{
  "messages": [],
    "data": [
        {
            "id": int,
            "name": string
        },
    ]
}
```

**Obtener todos los productos de una categoría**  
`GET /api/categories/:idCategory`  
Body Response:  
```json  
{
    "messages": [],
    "data": {
        "name": string,
        "products": [
            {
                "id": int,
                "name": strin,
                "price": float,
                "stock": int
            },
        ]
    }
}
```

**Crear una categoría**  
`POST /api/categories`  
Body Request:
```json
{
  "name": "string"
} 
```  
Body Response:  
```json  
{
    "messages": [
        {
            "type": "success",
            "text": string
        }
    ],
    "data": {
        "name": string
    }
}
```

---

# Products

**Obtener un producto**  
`GET /api/product/:idProduct`  
Body Response:  
```json  
{
    "messages": [],
    "data": {
        "id": int,
        "name": string,
        "price": float,
        "category": {
            "id": int,
            "name": string
        }
    }
}
```

**Crear un producto**  
`POST /api/product`  
Body Request:  
```json
{
	"name" : string ,
	"stock":  int ,
	"categoryId":  int ,
	"price":  int
}
```  
Body Response:  
````json  
{
    "messages": [
        {
            "type": "success",
            "text": "Producto creado"
        }
    ],
    "data": {
        "name": string
    }
}  
```

---