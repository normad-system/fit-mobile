# Mobile API Contract

## Base URL

- Production: `https://fit-system.net/api`
- Development: `http://localhost:3000/api`

## Authentication

### POST /api/auth/login
- Request Body: `{ "email": string, "password": string }`
- Response: `{ "accessToken": string, "refreshToken": string }`

### POST /api/auth/refresh
- Request Body: `{ "refreshToken": string }`
- Response: `{ "accessToken": string, "refreshToken": string }`

## Headers

All authenticated requests must include:
```
Authorization: Bearer <accessToken>
```

## Error Format

```json
{
  "statusCode": 400,
  "message": "Error description",
  "error": "Bad Request"
}
```

## Notes

- API 문서(Swagger): `https://fit-system.net/api/docs`
- Rate Limit 적용됨
- JWT Access Token 만료: 15분
- JWT Refresh Token 만료: 7일
