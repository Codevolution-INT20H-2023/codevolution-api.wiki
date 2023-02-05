Recipes API wiki.


- ✅ Створити рецепт
- ✅ Оновити рецепт
- ✅ Видалити рецепт
- ✅ Отримати рецепт
- ✅ Отримати рецепти (за категоріями та з продуктами)
- ✅ Створити категорію рецепту
- ✅ Оновити категорію рецепту
- ✅ Видалити категорію рецепту
- ✅ Отримати категорії рецептів
- ✅ Отримати категорію рецептів
- ✅ Додати продукт до рецепту
- ✅ Оновити продукт рецепту
- ✅ Видалити продукт з рецепту
- ✅ Додати продукти до рецепту
- ✅ Оновити продукти рецепту
- ✅ Видалити продукти з рецепту
- ✅ Отримати продукт рецепту
- ✅ Отримати продукти рецепту

# Endpoints
### `POST /recipes`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  body: {
    name: string;
    description: string;
    difficulty: number;
    categoryId: string;
    products?: {
      ingredientId: string,
      amount: number,
      measure: string (Measure),
    }[];
  };
}
```
**Response body**
```ts
{
  body: {
    id: string;
    name: string;
    description: string;
    difficulty: number;
    category: {
      id: string;
      name: string;
    };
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
      measure: string (Measure);
    }[];
  };
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The minimum length of name is 2';
400 BadRequest: 'The maximum length of name is 50';
400 BadRequest: 'The name doesn\'t consist of ukrainian letters, apostrophe or dash';
400 BadRequest: 'The name is empty';
400 BadRequest: 'The minimum length of description is 2';
400 BadRequest: 'The maximum length of description is 4000';
400 BadRequest: 'The description is empty';
400 BadRequest: 'The difficulty is not a number';
400 BadRequest: 'The difficulty is empty';
400 BadRequest: 'The categoryId is not an UUIDv4';
400 BadRequest: 'The categoryId is empty';
400 BadRequest: 'The ingredientId is not an UUIDv4';
400 BadRequest: 'The ingredientId is empty';
400 BadRequest: 'The amount is not a number';
400 BadRequest: 'The amount is empty';
400 BadRequest: 'The measure is not an enum';
400 BadRequest: 'The measure is empty';
```

### `PATCH /recipes/:recipeId`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    recipeId: string;
  };
  body: {
    name: string;
    description: string;
    difficulty: number;
    categoryId: string;
  };
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'The minimum length of name is 2';
400 BadRequest: 'The maximum length of name is 50';
400 BadRequest: 'The name doesn\'t consist of ukrainian letters, apostrophe or dash';
400 BadRequest: 'The name is empty';
400 BadRequest: 'The minimum length of description is 2';
400 BadRequest: 'The maximum length of description is 4000';
400 BadRequest: 'The description is empty';
400 BadRequest: 'The difficulty is not a number';
400 BadRequest: 'The difficulty is empty';
400 BadRequest: 'The categoryId is not an UUIDv4';
400 BadRequest: 'The categoryId is empty';
400 BadRequest: 'The recipe id is invalid';
```

### `DELETE /recipes/:recipeId`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    recipeId: string;
  };
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'The recipe id is invalid';
```

### `GET /recipes/:recipeId`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**

```ts
{
  params: {
    recipeId: string;
  };
  query: {
    products: boolean;
  }
}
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
  products: { //if products == true
    ingredient: {
      id: string;
      name: string;
      category: {
        id: string;
        name: string;
      };
    };
    amount: number;
    measure: string (Measure);
  }[];
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The recipe id is invalid';
400 BadRequest: 'The products is not a boolean';
```

### `GET /recipes/:recipeId`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**

```ts
{
  params: {
    recipeId: string;
  };
  query: {
    products: boolean;
  }
}
```
**Response body**
```ts
{
  recipes: {
    id: string;
    name: string;
    category: {
      id: string;
      name: string;
    };
    difficulty: number;
    description: string;
    products: { //if products == true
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
    }[];
  }[];
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The products is not a boolean';
```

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

### `POST /recipes/:recipeId/products`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    recipeId: string;
  };
  body: {
    ingredientId: string;
    amount: number;
    measure: string (Measure);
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
  measure: string (Measure);
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The recipe\'s category id is invalid';
400 BadRequest: 'The ingredientId is not an UUIDv4';
400 BadRequest: 'The ingredientId is empty';
400 BadRequest: 'The amount is not a number';
400 BadRequest: 'The amount is empty';
400 BadRequest: 'The measure is not an enum';
400 BadRequest: 'The measure is empty';
```

### `PATCH /recipes/:recipeId/products/:ingredientId`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    recipeId: string;
    ingredientId: string;
  };
  body: {
    amount?: number;
    measure?: string (Measure);
  };
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'The recipe\'s category id is invalid';
400 BadRequest: 'The ingredient id is invalid';
400 BadRequest: 'The amount is not a number';
400 BadRequest: 'The measure is not an enum';
```

### `DELETE /recipes/:recipeId/products/:ingredientId`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    recipeId: string;
    ingredientId: string;
  };
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'The recipe\'s category id is invalid';
400 BadRequest: 'The ingredient id is invalid';
```

### `PUT /recipes/:recipeId/products`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    recipeId: string;
  };
  body: {
    products: {
      ingredientId: string;
      amount: number;
      measure: string (Measure);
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
    measure: string(Measure);
  }[];
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The recipe\'s category id is invalid';
400 BadRequest: 'The ingredientId is not an UUIDv4';
400 BadRequest: 'The ingredientId is empty';
400 BadRequest: 'The amount is not a number';
400 BadRequest: 'The amount is empty';
400 BadRequest: 'The measure is not an enum';
400 BadRequest: 'The measure is empty';
```

### `PATCH /recipes/:recipeId/products`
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
      amount?: number;
      measure?: string (Measure);
    }[];
  };
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'The recipe\'s category id is invalid';
400 BadRequest: 'The ingredientId is not an UUIDv4';
400 BadRequest: 'The ingredientId is empty';
400 BadRequest: 'The amount is not a number';
400 BadRequest: 'The measure is not an enum';
```

### `DELETE /recipes/:recipeId/products`
**Authorization**
```
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  body: {
    ingredients: string;[];
  };
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'The ingredientId is not an UUIDv4';
400 BadRequest: 'The ingredients array is empty';
```

### `GET /recipes/:recipeId/products`
**Authorization**
```
```
**Request options**
```ts
{
  params: {
    recipeId: string;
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
400 BadRequest: 'The ingredientId is not an UUIDv4';
400 BadRequest: 'The ingredients array is empty';
```

### `GET /recipes/:recipeId/products/:ingredientId`
**Authorization**
```
```
**Request options**
```ts
{
  params: {
    recipeId: string;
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
  measure: string(Measure);
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The ingredientId is not an UUIDv4';
400 BadRequest: 'The ingredients array is empty';
```