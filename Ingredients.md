Ingredients API wiki.

- ✅ Створити інгредієнт
- ✅ Оновити інгредієнт
- ✅ Видалити інгредієнт
- ✅ Отримати інгридієнти
- ✅ Отримати інгредієнт
- ✅ Отримати категорії
- ✅ Створити категорію інгредієнту
- ✅ Оновити категорію інгредієнту
- ✅ Видалити категорію інгредієнту
- ✅ Отримати міри інгредієнту
- ✅ Отримати міру інгредієнту
- ✅ Створити міру інгредієнту
- ✅ Створити міри інгредієнту
- ✅ Оновити міру інгредієнту
- ✅ Оновити міри інгредієнту
- ✅ Видалити міру інгредієнту
- ✅ Видалити міри інгредієнту

# Endpoints
### ``
**Authorization**
```ts
```
**Request options**
```ts
{
}
```
**Response body**
```ts
{
}
```
**Expected exceptions**
```ts
```

### `POST /ingredients`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  body: {
    name: string,
    standard: string (Measure),
    categoryId: string,
    measures?: {
      measure: string (Measure),
      toStandard: number,
    }[],
  }
}
```
**Response body**
```ts
{
  id: string,
  name: string,
  standard: string (Measure),
  categoryId: string,
  measures?: {
    measure: string (Measure),
    toStandard: number,
  }[],
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The minimum length of name is 2';
400 BadRequest: 'The maximum length of name is 30';
400 BadRequest: 'The name doesn\'t consist of ukrainian letters, apostrophe or dash';
400 BadRequest: 'The name is empty';
400 BadRequest: 'The standard is not an enum';
400 BadRequest: 'The standard is empty';
400 BadRequest: 'The categoryId is not an UUIDv4';
400 BadRequest: 'The categoryId is empty';
400 BadRequest: 'The toStandard is not a number';
400 BadRequest: 'The toStandard is empty';
```

### `PATCH /ingredients/:ingredientId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    ingredientId: string,
  },
  body: {
    name?: string,
    standard?: string (Measure),
    categoryId?: string,
  }
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'The ingredient id in invalid';
400 BadRequest: 'The minimum length of name is 2';
400 BadRequest: 'The maximum length of name is 30';
400 BadRequest: 'The name doesn\'t consist of ukrainian letters, apostrophe or dash';
400 BadRequest: 'The standard is not an enum';
400 BadRequest: 'The categoryId is not an UUIDv4';
```

### `DELETE /ingredients/:ingredientId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    ingredientId: string,
  }
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'The ingredient id is invalid';
```

### `GET /ingredients`
**Authorization**
```ts
```
**Request options**
```ts
{
  query: {
    search?: string,
    measures?: boolean,
    category?: boolean,
  },
}
```
**Response body**
```ts
{
  ingredients: {
    id: string,
    name: string,
    standard: string (Measure),
    categoryId?: string, // if category == false
    measures?: { // if measures == true
      measure: string (Measure),
      toStandard: number,
    }[],
  }[],
}

// if category == true

{
  categories: {
    id: string,
    name: string,
    ingredients: {
      id: string,
      name: string,
      standard: string (Measure),
      measures?: { //if measure == true,
        measure: string (Measure),
        toStandard: number,
      }[], 
    }[],
  }[],
}

```
**Expected exceptions**
```ts
400 BadRequest: 'The measures value is not a boolean';
400 BadRequest: 'The category value is not a boolean';
```

### `GET /ingredients/:ingredientId`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    ingredientId: string,
  },
  query: {
    measures?: boolean,
    category?: boolean,
  }
}
```
**Response body**
```ts
{
  id: string,
  name: string,
  standard: string (Measure),
  categoryId?: string, // if category == false
  category?: { // if category == true
    id: string,
    name: string,
  },
  measures?: { // if category == true
    measure: string (Measure),
    toStandard: number,
  }[],
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The ingredient id in invalid';
400 BadRequest: 'The measures value is not a boolean';
400 BadRequest: 'The category value is not a boolean';
```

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

### `GET /ingredients/:ingredientId/measures`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    ingredientId: string,
  }
}
```
**Response body**
```ts
{
  measures: {
    measure: string (Measure),
    toStandard: number,
  }
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The ingredient id is invalid'
```

### `GET /ingredients/:ingredientId/measures/:measure`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    ingredientId: string,
    measure: string (Measure),
  }
}
```
**Response body**
```ts
{
  toStandard: number,
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The ingredient id is invalid'
```

### `POST /ingredients/:ingredientId/measures`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    ingredientId: string,
  },
  body: {
    measure: string (Measure),
    toStandard: number,
  }
}
```
**Response body**
```ts
{
  measure: string (Measure),
  toStandard: number,
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The ingredient id is invalid'
400 BadRequest: 'The measure is not an enum'
400 BadRequest: 'The measure is empty'
400 BadRequest: 'The toStandard is not a number'
400 BadRequest: 'The toStandard is empty'
```

### `PUT /ingredients/:ingredientId/measures`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    ingredientId: string,
  },
  body: {
    measures: {
      measure: string (Measure),
      toStandard: number,
    }[],
  }
}
```
**Response body**
```ts
{
  measures: {
    measure: string (Measure),
    toStandard: number,
  }[],
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The ingredient id is invalid'
400 BadRequest: 'The measure is not an enum'
400 BadRequest: 'The measure is empty'
400 BadRequest: 'The toStandard is not a number'
400 BadRequest: 'The toStandard is empty'
```

### `PATCH /ingredients/:ingredientId/measures/:measure`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    ingredientId: string,
    measure: string (Measure),
  },
  body: {
    toStandard: number,
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'The ingredient id is invalid'
400 BadRequest: 'The measure is not an enum'
400 BadRequest: 'The measure is empty'
400 BadRequest: 'The toStandard is not a number'
400 BadRequest: 'The toStandard is empty'
```

### `PATCH /ingredients/:ingredientId/measures`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    ingredientId: string,
  },
  body: {
    measures: {
      measure: string (Measure),
      toStandard: number,
    }[],
  }
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'The ingredient id is invalid'
400 BadRequest: 'The measure is not an enum'
400 BadRequest: 'The measure is empty'
400 BadRequest: 'The toStandard is not a number'
400 BadRequest: 'The toStandard is empty'
```

### `DELETE /ingredients/:ingredientId/measures/:measure`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    ingredientId: string,
    measure: string (Measure),
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'The ingredient id is invalid'
```

### `DELETE /ingredients/:ingredientId/measures`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    ingredientId: string,
  },
  body: {
    measures: string[] (Measure[]),
  }
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'The ingredient id is invalid'
400 BadRequest: 'The measure is not an enum'
```