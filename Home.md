# Authentication

Add your long description here. This is a request for authentication. 

### Request Method : **POST**
### Permission Level: Everyone 

| Parameter | Default | Description                      |
|-----------|---------|----------------------------------|
| username  | NULL    | Unique username of specific user |
| email     | NULL    | Email of the specific user       |
| pass      | NULL    | password of the specific user    |

### HTTP Req
`https://someRandomURL.com/auth`

### Curl 
`curl -X POST -F 'name=linuxize' -F 'email=linuxize@example.com' -F 'pass=password' https://someRandomURL.com/auth`

### Example image 
![API Image ](https://uploads.toptal.io/blog/image/126831/toptal-blog-image-1533751174933-a300b2f6e34652244b82495106bcd9b4.png)

### Return : 
1. token: `someRandomeToken123456789`

### Error : 
1. Error code 
2. Error Message in json


