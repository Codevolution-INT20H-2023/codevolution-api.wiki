Global Measures API wiki.

- ✅ Встановити глобальну міру
- ✅ Оновити глобальну міру
- ✅ Видалити глобальну міру
- ✅ Отримати глобальну міру

# Endpoints

### `GET /globalMeasures`
**Authorization**
```ts
```
**Request options**
```ts
{
  query: {
    from: string (Measure);
    to: string (Measure);
  }
}
```
**Response body**
```ts
{
  from: string (Measure);
  to: string (Measure);
  coefficient: number;
}
```
**Expected exceptions**
```ts
```

### `POST /globalMeasures`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  body: {
    from: string (Measure);
    to: string (Measure);
    coefficient: number;
  }
}
```
**Response body**
```ts
{
  from: string (Measure);
  to: string (Measure);
  coefficient: number;
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The from is not an enum';
400 BadRequest: 'The from is empty';
400 BadRequest: 'The to is not an enum';
400 BadRequest: 'The to is empty';
400 BadRequest: 'The coefficient is not a number';
400 BadRequest: 'The coefficient is empty';
```

### `PATCH /globalMeasures`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  body: {
    from: string (Measure);
    to: string (Measure);
    coefficient: number;
  }
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 BadRequest: 'The from is not an enum';
400 BadRequest: 'The from is empty';
400 BadRequest: 'The to is not an enum';
400 BadRequest: 'The to is empty';
400 BadRequest: 'The coefficient is not a number';
400 BadRequest: 'The coefficient is empty';
```

### `DELETE /globalMeasures`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  body: {
    from: string (Measure);
    to: string (Measure);
  }
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
```
