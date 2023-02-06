Ingredient Categories API wiki.

- ✅ Отримати категорії
- ✅ Створити категорію інгредієнту
- ✅ Оновити категорію інгредієнту
- ✅ Видалити категорію інгредієнту

# Endpoints

### `GET /ingredientCategories`
**Authorization**
```ts
```
**Request options**
```ts
{
  query: {
    search?: string,
  }
}
```
**Response body**
```ts
{
  categories: {
    id: string,
    name: string,
  }[],
}
```
**Expected exceptions**
```ts
```

### `POST /ingredientCategories`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  body: {
    name: string,
  }
}
```
**Response body**
```ts
{
  id: string,
  name: string,
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The minimum length of name is 2';
400 BadRequest: 'The maximum length of name is 30';
400 BadRequest: 'The name doesn\'t consist of ukrainian letters, apostrophe or dash';
400 BadRequest: 'The name is empty';
```

### `PATCH /ingredientCategories/:ingredientCategoryId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    ingredientCategoryId: string,
  },
  body: {
    name: string,
  }
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'The minimum length of name is 2';
400 BadRequest: 'The maximum length of name is 30';
400 BadRequest: 'The name doesn\'t consist of ukrainian letters, apostrophe or dash';
400 BadRequest: 'The name is empty';
```

### `DELETE /ingredientCategories/:ingredientCategoryId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    ingredientCategoryId: string,
  }
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
```
