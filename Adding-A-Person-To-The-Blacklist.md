To add a person to the blacklist use the following endpoints:

**POST** /api/v1/blacklist

Parameter:
> `{`
>   `"Reason": "Blacklist Reason",`
>   `"FirstName": "John",`
>   `"LastName": "Doe",`
>   `"Email": "john@doe.com",`
>   `"Phone": "01234567",`
>   `"DateOfBirth": "1980-12-25",`
>   `"DrivingLicense": "01234567",`
>   `"UnitNumber": "01",`
>   `"StreetNumber": "12",`
>   `"Street": "Street",`
>   `"City": "City",`
>   `"StateCode": "NSW",`
>   `"PostCode": "2001"`
> `}`

Response Code: 
`200`

Response Body: 
`no content`

CURL:
`curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' --header 'Authorization: Basic <base64_encoded_credentials>' -d '{ \ `
   `"Reason": "Blacklist Reason", \ `
   `"FirstName": "John", \ `
   `"LastName": "Doe", \ `
   `"Email": "john%40doe.com", \ `
   `"Phone": "01234567", \ `
   `"DateOfBirth": "1980-12-25", \ `
   `"DrivingLicense": "01234567", \ `
   `"UnitNumber": "01", \ `
   `"StreetNumber": "12", \ `
   `"Street": "Street", \ `
   `"City": "City", \ `
   `"StateCode": "NSW", \ `
   `"PostCode": "2001" \ `
 `} \ `
 `' 'https://<url>/api/v1/blacklist'`