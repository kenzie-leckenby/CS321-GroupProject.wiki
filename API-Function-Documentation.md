### Preface
For simplicity you should never be directly calling the API in pages, as it can cause issues with pages running on the client, so instead I have provided functions that will call them separately and provide values to be used to update react states so refreshing the page for new database data isn't necessary. The segment of code at the end of the params of each function related to modifying a product is for that state update, and for ease of understanding I have included the implied state update. But individual states will need to be setup per page following the react `useState` format, 
```tsx
const [value, setValue] = useState(defaultValue);
```



### `setNameProduct`
Makes an API call to the database and modifies the name then optionally returns the new name.
```tsx
/**
 * @param {ObjectId} id - The ObjectId of the product you are trying to modify.
 * @param {String} newName - Value you want to assign to the name of that product.
 * @param {(newName: String) => void} [onUpdate] - Optional return value of the name post update.
 */
setNameProduct({ id, newName, onUpdate: (newName) => setName(newName) })
```

### `setDescriptionProduct`
Makes an API call to the database and modifies the description then optionally returns the new description.
```tsx
/**
 * @param {ObjectId} id - The ObjectId of the product you are trying to modify.
 * @param {String} newDescription - Value you want to assign to the description of that product.
 * @param {(newDescription: String) => void} [onUpdate] - Optional return value of the description post update.
 */
setDescriptionProduct({ id, newDescription, onUpdate: (newDescription) => setDescription(newDescription) })
```

### `setPriceProduct`
Makes an API call to the database and modifies the price then optionally returns the new price.
```tsx
/**
 * @param id - The ObjectId of the product you are trying to modify.
 * @param newPrice - Value you want to assign to the price of that product.
 * @param onUpdate - Optional return value of the price post update.
 */
setPriceProduct({ id, newPrice, onUpdate: (newPrice) => setPrice(newPrice) })
```
