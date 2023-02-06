Users API wiki.

- ✅ Додати продукт до юзера
- ✅ Оновити продукт юзера
- ✅ Видалити продукт у юзера
- ✅ Додати продукти до юзера
- ✅ Оновити продукти юзера
- ✅ Видалити продукти у юзера
- ✅ Отримати продукти юзера
- ✅ Отримати продукт юзера
- ✅ Отримати доступні юзеру рецепти

# Endpoints

### `POST /users/:userId/products`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    userId: string;
  };
  body: {
    ingredientId: string;
    amount: number;
  };
}
```
**Response body**
```ts
{
  ingredient: {
    id: string;
    name: string;
    category: {
      id: string;
      name: string;
    };
  };
  amount: number;
}
```
**Expected exceptions**
```ts
400 BadRequest: 'You do not have right to access this user';
400 BadRequest: 'The ingredientId is not an UUIDv4';
400 BadRequest: 'The ingredientId is empty';
400 BadRequest: 'The amount is not a number';
400 BadRequest: 'The amount is empty';
```

### `PATCH /users/:userId/products/:ingredientId`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    userId: string;
    ingredientId: string;
  };
  body: {
    amount: number;
  };
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'You do not have right to access this user';
400 BadRequest: 'The ingredient id is invalid';
400 BadRequest: 'The amount is not a number';
400 BadRequest: 'The amount is empty';
```

### `DELETE /users/:userId/products/:ingredientId`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    userId: string;
    ingredientId: string;
  };
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'You do not have right to access this user';
400 BadRequest: 'The ingredient id is invalid';
```

### `PUT /users/:userId/products`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    userId: string;
  };
  body: {
    products: {
      ingredientId: string;
      amount: number;
    }[];
  };
}
```
**Response body**
```ts
{
  products: {
    ingredient: {
      id: string;
      name: string;
      category: {
        id: string;
        name: string;
      };
    };
    amount: number;
  }[];
}
```
**Expected exceptions**
```ts
400 BadRequest: 'You do not have right to access this user';
400 BadRequest: 'The ingredientId is not an UUIDv4';
400 BadRequest: 'The ingredientId is empty';
400 BadRequest: 'The amount is not a number';
400 BadRequest: 'The amount is empty';
```

### `PATCH /users/:userId/products`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  body: {
    products: {
      ingredientId: string;
      amount: number;
    }[];
  };
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'You do not have right to access this user';
400 BadRequest: 'The ingredientId is not an UUIDv4';
400 BadRequest: 'The ingredientId is empty';
400 BadRequest: 'The amount is not a number';
400 BadRequest: 'The amount is empty';
```

### `DELETE /users/:userId/products`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  body: {
    ingredients: string[];
  };
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'You do not have right to access this user';
400 BadRequest: 'The ingredientId is not an UUIDv4';
400 BadRequest: 'The ingredients array is empty';
```

### `GET /users/:userId/products`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    userId: string;
  };
}
```
**Response body**
```ts
{
  products: {
    ingredient: {
      id: string;
      name: string;
      category: {
        id: string;
        name: string;
      };
    };
    amount: number;
    measure: string(Measure);
  }
}
```
**Expected exceptions**
```ts
400 BadRequest: 'You do not have right to access this user';
```

### `GET /users/:userId/products/:ingredientId`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    userId: string;
    ingredientId: string;
  };
}
```
**Response body**
```ts
{
  ingredient: {
    id: string;
    name: string;
    category: {
      id: string;
      name: string;
    };
  };
  amount: number;
}
```
**Expected exceptions**
```ts
400 BadRequest: 'You do not have right to access this user';
400 BadRequest: 'The ingredient id is invalid';
```

### `GET /users/:userId/availableRecipes`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**
```ts
```
**Response body**
```ts
{
  id: string;
  name: string;
  category: {
    id: string;
    name: string;
  };
  difficulty: number;
  description: string;
}
```
**Expected exceptions**
```ts
```