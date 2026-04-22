### Preface
For simplicity you should never be directly calling the API in pages, as it can cause issues with pages running on the client, so instead I have provided functions that will call them separately and provide values to be used to update react states so refreshing the page for new database data isn't necessary.

### `setNameProduct`
```tsx
/**
 * Makes an API call to the database and modifies the name then optionally returns the new name.
 * @param {ObjectId} id - The ObjectId of the product you are trying to modify.
 * @param {String} newName - Value you want to assign to the name of that product.
 * @param {(newQuantity: String) => void} [onUpdate] - Optional return value of the name post update.
 */
setNameProduct(id, newName, onUpdate)
```
