### Description
This API will be used for the external applications to get authorized to get Bozzuto Snapshot Data. External Applications has to be registered to use Bozzuto Portfolio Snapshot to get access. This can be done using Admin portal. After registration, it will provide a Client ID and Client Secret to use our APIs  
### Method
    POST
### Request
***  
**Headers**
* Content-type: application/x-www-form-urlencoded
***  
**Body**  

| Parameter | Content | Description |  
| --- | --- | --- |
| client_id | <client_id> | Client ID can be obtained after registration. |
| client_secret | <client_secret> | Client Secret can be obtained after registration. |
| grant_type | client_credentials |  |
***
### Response
***
| Parameter | Content | Description |
| --- | --- | --- |
| access_token | <access_token> | Access token issued has a length of 30 characters. |
| expires_in | <expiry_time_in_seconds> | Time after which the token expires in seconds. |
| token_type | Bearer | |
| scope | Read/Write | |
***
### Sample Request
     http://<portfolio-domain>/api/authorize
### Sample Response
    {
        "expires_in": 36000,
        "access_token": "WZI4888888888888888888888888M",
        "token_type": "Bearer",
        "scope": "write read"
    }