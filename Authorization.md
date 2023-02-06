Authorization API wiki.

- ✅ Зареєструватися
- ✅ Авторизуватися

# Endpoints

### `POST /auth/register`
**Authorization**
```ts
```
**Request options**
```ts
{
  body: {
    email: string,
    password: string,
  }
}
```
**Response body**
```ts
{
  accessToken: string,
}
```
**Expected exceptions**
```ts
400 BadRequest: 'Email is already registered'
```

### `POST /auth/login`
**Authorization**
```ts
```
**Request options**
```ts
{
  body: {
    email: string,
    password: string,
  }
}
```
**Response body**
```ts
{
  accessToken: string,
}
```
**Expected exceptions**
```ts
400 BadRequest: 'The email or password are incorrect'
```
