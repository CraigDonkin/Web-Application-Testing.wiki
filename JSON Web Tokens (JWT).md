# JSON Web Tokens (JWT)

```
Base64(Header).Base64(Data or
payload).Base64(Signature)

xxxxx.yyyyy.zzzzz
```

- Used for transmitting information between parties as a JSON object

- Digitally signed for integrity checking

  - HMAC
  - Public/Private Key

- Uses

  - Authorisation
  - Information Exchange

- Typically passed in a HTTP Header

  

  ```
  Authorization: Bearer <token>
  ```

  

## Header

- Consistes of the type of token and the algo used
- Default algo is HS256 (HMAC SHA256)
  - Symetric
- RS256 
  - Asymetric

```
{
	"alg": "HS256"
	"typ": "JWT"
}
```

## Payload

- Claims
  - Statements about an entirty 
  - Registered
    - Not mandatatory but recommended 
      - Iss (issuer)
      - exp (expiration time)
      - sub (subject)
      - aud (audience)
    - Public
      - Defined by those using JWT
    - Private
      - Custom claimes that can share info between parties 

```
{
	"sub": "1234567890",
	"name": "John Doe",
	"admin": true
}
```

## Signature

- Used to verify the JWT wasn't changed 
- Can also verify the sender where public/private is used 

## Attacks

### Sensitive information

- Base64 decode
- Anything super sensitive? 

### None Algo

- Some sites may support 'none' for the algorithm
- Decode the JWT, change the algo to none, remove the signature then base64 encode
  - Be careful about expiration time when modifying 

### Switching Signature

- Modify the algo to HS256 from RS256
- Then use the RSA public key to sign the data 

### Brute Force Secret

- Try to brute force the secret used to sign the JWT 
- Modify > Add new signature 

## Tools

https://github.com/ticarpi/jwt_tool

https://github.com/brendan-rius/c-jwt-cracker

<https://github.com/jpadilla/pyjwt>

## Resources

<https://medium.com/vandium-software/5-easy-steps-to-understanding-json-web-tokens-jwt-1164c0adfcec>

<https://jwt.io/introduction/>

<https://jwt.io/>

<https://medium.com/101-writeups/hacking-json-web-token-jwt-233fe6c862e6>