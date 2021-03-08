# REST endpointy

## Users
_V tejto časti sú podporované operácie na prácu s používateľom._

### Upraviť používateľa

Upraví dáta používeľa s dátami z requestu a vráti novo upraveného používateľa.

`PUT` `/api/users/{ID}`  

**Požadovaná autentifikácia** : ÁNO  
**Autorizácia** : ÁNO  

#### Úspešná odpoveď

**Kód** : `200 OK`

#### Vzorová požiadavka
`PUT /api/users/456`

```json
{
	"name": "NewUsername",
	"email": "Email@Email.com",
	"password": "123456"
}
```

#### Vzorová odpoveď
`200 OK`

```json
{
	"id": 456,
	"email": "Email@Email.com",
	"password": "123456",
        "created_at": "2021-04-16 23:56:04",
        "upadted_at": "2021-04-17 20:50:14",
}
```
