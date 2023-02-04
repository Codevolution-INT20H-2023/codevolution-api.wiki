Ingredients API wiki.

- [ ] Створити інгредієнт
- [ ] Оновити інгредієнт
- [ ] Видалити інгредієнт
- [ ] Отримати інгредієнт
- [ ] Отримати інгредієнт з мірами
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
### `GET /v2/teachers/`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{  
  query: {
    page?: number,
    pageSize?: number,
    search?: string,
    sort?: string,
    order?: 'asc' | 'desc',
  }
}
```
**Response body**
```ts
{
  teachers:{
  id: string,
  firstName: string,
  middleName: string,
  lastName: string,
  description: string,
  avatar: string,
  }[]
}
```
**Expected exceptions**
```ts
400 InvalidQueryException: 'page must be a number'
400 InvalidQueryException: 'pageSize must be a number'
400 InvalidQueryException: 'wrong value for order'
```
