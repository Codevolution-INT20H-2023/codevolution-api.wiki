Recipe Categories API wiki.

- ✅ Створити категорію рецепту
- ✅ Оновити категорію рецепту
- ✅ Видалити категорію рецепту
- ✅ Отримати категорії рецептів
- ✅ Отримати категорію рецептів

# Endpoints

### `POST /recipeCategories`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**

```ts
{
  body: {
    name: string;
  }
}
```
**Response body**
```ts
{
  id: string;
  name: string;
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The minimum length of name is 2';
400 BadRequest: 'The maximum length of name is 30';
400 BadRequest: 'The name doesn\'t consist of ukrainian letters, apostrophe or dash';
400 BadRequest: 'The name is empty';
```

### `PATCH /recipeCategories/:recipeCategoryId`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**

```ts
{
  params: {
    recipeCategoryId: string;
  };
  body: {
    name: string;
  }
}
```
**Response body**
```ts
{
  id: string;
  name: string;
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The minimum length of name is 2';
400 BadRequest: 'The maximum length of name is 30';
400 BadRequest: 'The name doesn\'t consist of ukrainian letters, apostrophe or dash';
400 BadRequest: 'The name is empty';
400 BadRequest: 'The recipe\'s category id is invalid';
```

### `DELETE /recipeCategories/:recipeCategoryId`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**

```ts
{
  params: {
    recipeCategoryId: string;
  };
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'The recipe\'s category id is invalid';
```

### `GET /recipeCategories`
**Authorization**
```
```
**Request options**
```ts
```
**Response body**
```ts
{
  categories: {
    id: string;
    name: string;
  }[];
}
```
**Expected exceptions**
```ts
```

### `GET /recipeCategories/:recipeCategoryId`
**Authorization**
```
```
**Request options**
```ts
{
  params: {
    recipeCategoryId: string;
  };
}
```
**Response body**
```ts
{
  categories: {
    id: string;
    name: string;
  }[];
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The recipe\'s category id is invalid';
```
