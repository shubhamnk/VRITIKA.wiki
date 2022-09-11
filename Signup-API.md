# Request
`curl --location --request POST 'localhost:8000/api/auth/signup' \
--header 'Content-Type:  application/json' \
--header 'X-Requested-With:  XMLHttpRequest' \
--header 'Cookie: XSRF-TOKEN=eyJpdiI6InVhK0VESjRFMkdzQ2hubDN1K2N5K2c9PSIsInZhbHVlIjoidk5wTFZlRDNTdFEzcmxrU1B3NGVBK1JOZ3V0a1wva2JybFN1SnF6dnRcL0dpRGh5RFNNMmt3eUNMbjg3dzZYY0tqIiwibWFjIjoiMDNlNWViNDJkMmU2ZDI1NDhkNjNiMTg0NTQ2ZWQwODJmNTNlMGEwN2MyYzA0ZWM2NWEwYTg1ZGM1MWFjYjYxZCJ9; laravel_session=eyJpdiI6IkhpT2psbmYrS1g5c2N5WHlJcWdIMUE9PSIsInZhbHVlIjoiMnFFak5vMFNvY2tGNmFiTXlXRWZ3UUFHdmJZRHJQbTlWUHdrT0p6RXZqZm1zVlE0K1JDOFU0Qm05cHhjaXdrZiIsIm1hYyI6ImMyMDEwMTk0NTU1N2IwNDM1OWRiZWU2MmIyYTFiYjJhZTc5OTExNjVhZjcyM2ZmY2RjY2QwNTRkMTMxY2NiMTMifQ%3D%3D' \
--data-raw '{
    "name": "Agent",
    "email": "abc@xyz.com",
    "password": "1234567890",
    "password_confirmation":"1234567890"

}'`
# Response
`{
    "message": "Successfully created user!"
}`