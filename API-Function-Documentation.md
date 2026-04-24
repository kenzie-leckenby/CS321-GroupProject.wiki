## Preface
Before you can use any of this you will have to add a new file in your root directory called `.env.local` which contains the following lines,
```env
MONGODB_DIRECTURI=mongodb://username:password@ac-xizvu92-shard-00-00.l2npdq8.mongodb.net:27017,ac-xizvu92-shard-00-01.l2npdq8.mongodb.net:27017,ac-xizvu92-shard-00-02.l2npdq8.mongodb.net:27017/store?authSource=admin&tls=true&appName=ProductDatabase
NEXT_PUBLIC_BASE_URL=http://localhost:3000
```
> [!NOTE]
> You will have to replace the `username` and `password` with the values I gave you

Afterwords you will likely have to refresh your cache with the command below in your terminal.
```bash
Remove-Item -Recurse -Force .next
```

For simplicity you should never be directly calling the API in pages, as it can cause issues with pages running on the client, so instead I have provided functions that will call them separately and provide values to be used to update react states so refreshing the page for new database data isn't necessary. The segment of code at the end of the params of each function related to modifying a product is for that state update, and for ease of understanding I have included the implied state update. But individual states will need to be setup per page following the react `useState` format, 
```tsx
const [value, setValue] = useState(defaultValue);
```
Also keep in mind that many of these functions are async and promise values, in which case you need to handle them using React's built in `useEffect()`. This is mostly only needed at the start of files for assigning initial states, for example here is a sample implementation placed within the default function,
```tsx
const [product, setProduct] = useState<Product | null>(null);
    
const [name, setName] = useState('');
const [description, setDescription] = useState('');
const [quantity, setQuantity] = useState(0);
const [price, setPrice] = useState(0);
const [imageUrl, setImageUrl] = useState('');

// Once product is loaded then we can assign states.
useEffect(() => {
    getProduct(id).then((product) => {
        setProduct(product);
        setName(product.name);
        setDescription(product.description);
        setQuantity(product.quantity);
        setPrice(product.price);
        setImageUrl(product.imageUrl);
    });
}, []);

// If Product is not loaded return a circular progress indicator to prevent hydration errors.
if (product === null) return (
    <Container sx={{display: 'flex', justifyContent: 'center', alignContent: 'center'}}>
        <CircularProgress />
    </Container>

);
```
React is fairly strict about maintaining a strict server-side and client-side, so any page with async functions will immediately be flagged as server-side. So do make sure to use effects and states where appropriate.  
\
All functions shown here can be imported individually using,
```tsx
import { functionName } from '@/util/productFunctions';
```
And if you want to look at the function code directly you can go here [`productFunctions.tsx`](https://github.com/kenzie-leckenby/CS321-GroupProject/blob/main/util/productFunctions.tsx).

## Creating, Deleting, and Getting Products
These functions will return either an object of type `Product` or `Product[]` which, if needed, can be imported as so,
```tsx
import { Product } from  '@/lib/productInterface';
```
And for posterity said interface looks like so, 
```tsx
export interface Product {
    _id: string;
    name: string;
    price: number;
    quantity: number;
    description: string;
    imageUrl: string;
}
```

### `createProduct`
Makes an API call to the database and adds the new Product.
```tsx
/**
 * @param {Omit<Product, '_id'>} product - The object of type `Product` that you want to add to the database.
 * @returns an object, of type `Product`, which contains the new Product (with _id)
 */
createProduct(product)
```
> [!NOTE]
> When creating a new product you will have to either pass a custom object or create an inline object. An example for both mentioned methods are below.
> ```tsx
> const newProduct: NewProduct = {
>    name: 'Sprite',
>    price: 2.99,
>    quantity: 10,
>    description: 'Crisp and cold',
>    imageUrl: 'https://example.com/sprite.png'
> }
> ```
> ```tsx
> await createProduct({
>     name: 'Sprite',
>     price: 2.99,
>     quantity: 10,
>     description: 'Crisp and cold',
>     imageUrl: 'https://example.com/sprite.png'
> });
> ```

### `deleteProduct`
```tsx
Makes an API call to the database and removes the desired product.
/**
 * @param {string} id - The ObjectId of the product you are trying to delete.
 */
deleteProduct(id)
```

### `getProduct`
Makes an API call to the database and gets the JSON information of the product at the given id value.
```tsx
/**
 * @param {string} id - The ObjectId of the product you are trying to get.
 * @returns an object, of type `Product`, which contains the desired product's information.
 */
getProduct(id)
```

### `getAllProducts`
Makes an API call to the database and gets the JSON information of every product.
```tsx
/**
 * @returns an array of objects, of type `Product`, which contains the product's information.
 */
getAllProducts()
```

## Modifying Products
Every function here will require the `ObjectId` of the product that you are trying to modify which can be gotten as shown above. Keep in mind, that for dynamic pages the slug parameter is the ObjectId.
### `setNameProduct`
Makes an API call to the database and modifies the name then optionally returns the new name.
```tsx
/**
 * @param {string} id - The ObjectId of the product you are trying to modify.
 * @param {string} newName - Value you want to assign to the name of that product.
 * @param {(newName: string) => void} [onUpdate] - Optional return value of the name post update.
 */
setNameProduct({ id: productId, newName: newName, onUpdate: (newName) => setName(newName) })
```

### `setDescriptionProduct`
Makes an API call to the database and modifies the description then optionally returns the new description.
```tsx
/**
 * @param {string} id - The ObjectId of the product you are trying to modify.
 * @param {string} newDescription - Value you want to assign to the description of that product.
 * @param {(newDescription: string) => void} [onUpdate] - Optional return value of the description post update.
 */
setDescriptionProduct({ id: productId, newDescription: newDescription, onUpdate: (newDescription) => setDescription(newDescription) })
```

### `setPriceProduct`
Makes an API call to the database and modifies the price then optionally returns the new price.
```tsx
/**
 * @param {string} id - The ObjectId of the product you are trying to modify.
 * @param {number} newPrice - Value you want to assign to the price of that product.
 * @param {(newPrice: number) => void} [onUpdate] - Optional return value of the price post update.
 */
setPriceProduct({ id: productId, newPrice: newPrice, onUpdate: (newPrice) => setPrice(newPrice) })
```

### `incrementProduct`
Makes an API call to the database and increments the quantity.
```tsx
/**
 * @param {string} id - The ObjectId of the product you are trying to modify.
 * @param {(newQuantity: number) => void} onUpdate - Optional return value of the quantity post update.
 */
incrementProduct({ id: productId, onUpdate: (newQuantity) => setQuantity(newQuantity) })
```

### `decrementProduct`
Makes an API call to the database and decrements the quantity.
```tsx
/**
 * @param {string} id - The ObjectId of the product you are trying to modify.
 * @param {(newQuantity: number) => void} onUpdate - Optional return value of the quantity post update.
 */
decrementProduct({ id: productId, onUpdate: (newQuantity) => setQuantity(newQuantity) })
```

### `setQuantityProduct`
Makes an API call to the database and modifies the quantity then optionally returns the new quantity.
```tsx
/**
 * @param {string} id - The ObjectId of the product you are trying to modify.
 * @param {number} newQuantity - Value you want to assign to the quantity of that product.
 * @param {(newQuantity: number) => void} onUpdate - Optional return value of the quantity post update.
 */
setQuantityProduct({ id: productId, newQuantity: newQuantity, onUpdate: (newQuantity) => setQuantity(newQuantity) }) {
```

### `setImageUrl`
Makes an API call to the database and modifies the imageUrl then optionally returns the new imageUrl.
```tsx
/**
 * @param {string} id - The ObjectId of the product you are trying to modify.
 * @param {string} newImageUrl - Value you want to assign to the imageUrl of that product.
 * @param {(newImageUrl: string) => void} onUpdate - Optional return value of the imageUrl post update.
 */
setImageUrlProduct({ id: productId, newImageUrl: newImageUrl, onUpdate: (newImageUrl) => setImageUrl(newImageUrl) })
```

## Sample Implementation
```tsx
<IconButton onClick={() => decrementProduct({id: product._id, onUpdate: (newQuantity) => setQuantity(newQuantity)})}>
    <RemoveIcon />
</IconButton>
```


