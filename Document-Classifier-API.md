# Node Server 
* Local: http://0.0.0.0:6060
* Deployed on Azure Linux VM: http://13.90.84.237:6060

## Endpoints
### **Predict**

1- Predict with no custom number of matches will return the best match
* Route: `/predict`
* Method: POST
* Sample Request
~~~
{
    "img": <img in base-64>
}
~~~
* Sample Response
~~~
{
  "matches": [
    {
      "confidence": 0.9964351654052734,
      "rank": 1,
      "template_id": "STCOB599"
    }
  ],
  "model version": "1.0"
}
~~~
2- Predict with a custom number of n matches
* Route: `/predict`
* Method: POST
* Sample Request
~~~
{
    "numMatches": 2,
    "img": <img in base-64>
}
~~~
* Sample Response
~~~
{
  "matches": [
    {
      "confidence": 0.9964351654052734,
      "rank": 1,
      "template_id": "STCOB599"
    },
    {
      "confidence": 0.0020029093138873577,
      "rank": 2,
      "template_id": "STCOB592"
    }
  ],
  "model version": "1.0"
}
~~~
### **Train**
* Route: `/train`
* Method: POST
* Sample Request
~~~
{
    "testing": <optional if set to true will only return Reached Endpoint>
    "template_id":"test-id"
    "img": <img in base-64>
}
~~~
* Sample Response
~~~
Training in process!
~~~