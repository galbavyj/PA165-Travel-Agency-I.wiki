#Travel Agency 

## The official assignment from IS

> Travel Agency needs a system for online holidays booking. The system should store information about these entities:

> * Trip - date from, date to, destination, number of available trips, assigned Excursions the clients could make on this trip
> * Excursion - date and duration, description, destination, price
> * Customer - personal data
> * Reservation - for each customer it should be stored, what trips with which excursions he has reserved

> Usage: Customer can browse trips catalogue, he can make reservations where he can also choose optional excursions on his trip. Administrator can use administrative interface for managing trips and excursions (CRUD) and also an ability to list all customers and reservations.



**Use Case Diagram**
![Use Case](https://i.imgsafe.org/79f4171bee.png)


**Class Diagram**
![](https://i.imgsafe.org/79f7ec0fb9.jpg)

## How to test rest:
Create a new excursion
curl -X POST -i -H "Content-Type: application/json" --data '{"id":null,"fromDate":"2017-01-01","durationInHours":3,"description":"Beautiful excursion with amazing views","place":"High Tatras","price":2000,"created":"2016-12-18","trip":null,"reservations":[],"excursionType":"ENTERTAINMENT"}' http://localhost:8080/pa165/rest/excursions/create

Find excursion, which you created
curl -i -X GET http://localhost:8080/pa165/rest/excursions/3

Update your excursion
curl -X PUT -i -H "Content-Type: application/json" --data '{"id":3,"fromDate":"2017-01-01","durationInHours":3,"description":"New description","place":"High Tatras","price":2000,"created":"2016-12-18","trip":null,"reservations":[],"excursionType":"ENTERTAINMENT"}' http://localhost:8080/pa165/rest/excursions/update

Check updated excursion
curl -i -X GET http://localhost:8080/pa165/rest/excursions/3

Delete your excursion
curl -i -X DELETE http://localhost:8080/pa165/rest/excursions/3

Check that excursion was deleted (this will result to an error)
curl -i -X GET http://localhost:8080/pa165/rest/excursions/3

Find all excursions:
curl -i -X GET http://localhost:8080/pa165/rest/excursions

## Login details
customer@gmail.com password customer
admin@gmail.com password admin