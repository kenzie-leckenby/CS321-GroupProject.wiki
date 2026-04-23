## Preface
This page is just documentation for the API calls and the routing for those calls themselves. If you are are trying to create, get, or modify products please reference [API Function Documentation](https://github.com/kenzie-leckenby/CS321-GroupProject/wiki/API-Function-Documentation) instead as this is just what is happening under the hood for those functions.

## Summary of Endpoints
| Method | Endpoint | Description | Returns |
| ------ | -------- | ----------- | ------- |
| `GET` | `/api/products` | Gets all products | `Promise <Product[]>` |
| `POST` | `/api/products` | Creates a new product | `Promise <Product>` |
| `GET` | `/api/products/[id]` | Gets one product | `Promise <Product>` |
| `PATCH` | `/api/products/[id]` | Edit any field of the product | `Promise <Product>` |
| `DELETE` | `/api/products/[id]` | Remove a product | `Promise <DeleteResult>` |
| `PATCH` | `/api/products/[id]/increment` | Increment quantity of a product | `Promise <Product>` |
| `PATCH` | `/api/products/[id]/decrement` | Decrement quantity of a product | `Promise <Product>` |

> [!NOTE]
> Technically speaking it returns a `Document`, but said document can easily (and should) be type-cast to type `Product`.

 Format of document returned by API 
```json
{
    _id: string,
    name: string,
    price: number,
    quantity: number,
    description: string,
    imageUrl: string
}
```
## API Call Examples
### `/api/products`
#### `GET`
Gets all products currently within the database.
```tsx
const res = await fetch(`/api/products`, {
    cache: 'no-store'
});
const response: Product[] = res.json();
```

#### `POST`
Adds a given object of type `Product` to the database.
```tsx
const res = await fetch('/api/products', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(someProduct)
});
const response: Product = res.json();
```
### `api/products/[id]`
#### `GET`
Gets a product in the database based on the id given in the slug.
```tsx

```


