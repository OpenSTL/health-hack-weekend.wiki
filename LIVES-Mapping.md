This is a mapping of City of St Louis Health Inspections to the LIVES specification  
businesses.csv - **Done** *required* [spec](http://www.yelp.com/healthscores#businesses)  
inspections.csv - **Not Started** *required* [spec](http://www.yelp.com/healthscores#inspections)  
violations.csv - **Not Started** *optional* [spec](http://www.yelp.com/healthscores#violations)  
feed_info.csv - **Not Started** *optional* [spec](http://www.yelp.com/healthscores#feed_info)  
legend.csv - **Not Started** *optional* [spec](http://www.yelp.com/healthscores#legend)  
  
###businesses.csv <- food-establishments.csv
| LIVES        | City            |  
| ------------ | --------------- |  
| business_id  | business_id     |  
| name         | name            |  
| address      | address         |  
| city         | "Saint Louis"   |  
| state        | "MO"            |  
| postal_code  | *Not Available* |  
| latitude     | *Not Available* |  
| longitude    | *Not Available* |  
| phone_number | *Not Available* |  
  
###businesses.csv <- food-establishments-rough-geocode.json
| LIVES        | City            |  
| ------------ | --------------- |  
| business_id  | business_       |  
| name         | name            |  
| address      | address         |  
| city         | city            |  
| state        | state           |  
| postal_code  | postal_co       |  
| latitude     | coordinates[1]  |  
| longitude    | coordinates[0]  |  
| phone_number | PhoneDayN + E   |  