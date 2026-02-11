# Categories

**Obtener todas las categorías**  
`GET /api/categories`  
Body response:  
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

**Crear una categoría**  
`POST /api/categories`  
Body Request:
```json
{
  "name": "string"
} 
```

---

# Products

**Obtener un producto**  
`GET /api/product/:idProduct`

**Crear un productos**  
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

---