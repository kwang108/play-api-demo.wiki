Welcome to the play-api-demo wiki!

curl -X POST "http://localhost:9000/api/property" -d '{"mlsId":1234567, "listingPrice": 600000}' -i -H "Content-type: application/json"

curl -X GET "http://localhost:9000/api/property/1234567" -i

curl -X PUT "http://localhost:9000/api/property/1234567" -d '{"propertyType":"condo", "listingPrice": 550000}' -i -H "Content-type: application/json"

curl -x GET "http://localhost:9000/api/property?mlsId=1234567"

curl -x GET "http://localhost:9000/api/property?mlsId=123456&propertyType=condo"