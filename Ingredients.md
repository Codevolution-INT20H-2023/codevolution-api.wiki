Ingredients API wiki.

- [ ] Створити інгредієнт
- [ ] Оновити інгредієнт
- [ ] Видалити інгредієнт
- [ ] Отримати інгридієнти
- [ ] Отримати інгредієнт
- [ ] Отримати категорії
- [ ] Створити категорію інгредієнту
- [ ] Оновити категорію інгредієнту
- [ ] Видалити категорію інгредієнту
- [ ] Отримати міри інгредієнту
- [ ] Отримати міру інгредієнту
- [ ] Створити міру інгредієнту
- [ ] Створити міри інгредієнту
- [ ] Оновити міру інгредієнту
- [ ] Оновити міри інгредієнту
- [ ] Видалити міру інгредієнту
- [ ] Видалити міри інгредієнту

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
    standart: string (Measure),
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
  standart: string (Measure),
  categoryId: string,
  measures?: {
    ingredientId: string,
    measure: string (Measure),
    toStandard: number,
  }[],
}
```
**Expected exceptions**
```ts
```