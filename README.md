## Catalog  Service

This service lets you add products and view all products.

It runs on port 8081.

GET /products — view all products

POST /products — add a product

Swagger: http://localhost:8081/swagger-ui/index.html

Products are stored in memory and are cleared when the service stops.

## SQL and Normalisation Lab
Final db<>fiddle session: https://dbfiddle.uk/thZKs4T2


## 
1. @Mock creates an object and @MockitoBean replaces a bean in Springs test context.
2. ProductService uses both repositories to access products and categories.
3. The response could contain incorrect data.JSON assertions check the content.
4. An invalid category should prevent product from getting saved.
5. No. a jpa test with database is needed.