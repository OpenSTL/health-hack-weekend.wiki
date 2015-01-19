This is a mapping of City of St Louis Health Inspections to the LIVES specification  
**Required** fields are in **bold**.  

For all of this information, may need filtering to just restaurants? Verify with Yelp.  
  
| File            | Status            | Required?    | Spec                                         |
| --------------- | ----------------- | ------------ | -------------------------------------------- |
| businesses.csv  | **Done**          | **required** | http://www.yelp.com/healthscores#businesses  |  
| inspections.csv | **Done**          | **required** | http://www.yelp.com/healthscores#inspections |  
| violations.csv  | **Not available** | *optional*   | http://www.yelp.com/healthscores#violations  |  
| feed_info.csv   | **Done**          | *optional*   | http://www.yelp.com/healthscores#feed_info   |  
| legend.csv      | **Missing info**  | *optional*   | http://www.yelp.com/healthscores#legend      |  
  
##businesses.csv <- food-establishments.csv
| LIVES            | City                         |  
| ---------------- | ---------------------------- |  
| **business_id**  | business_id                  |  
| **name**         | name                         |  
| **address**      | address                      |  
| city             | city                         |  
| state            | state                        |  
| postal_code      | postal_code                  |  
| latitude         | *Not Available*              |  
| longitude        | *Not Available*              |  
| phone_number     | PhoneDayNumber + PhoneDayExt |  
Need to filter for repeats in business_id and check for repeats in name.  \
Geocoding could add lat/long.  
  
##inspections.csv <- food-inspections-2014.csv
| LIVES            | City            |  
| ---------------- | --------------- |  
| **business_id**  | *Not Available* |  
| **score**        | TotHazardRating |  
| **date**         | InspectionDate  |  
| description      | *Undetermined*  |  
| type             | Type            |  
Will have to look up business_id from businesses.csv by name for now.  
Type has to be mapped to a valid type.  
Need something for description.  
####Type Mapping  
Available types are initial, routine, followup, complaint  
  
    Complaint            -> complaint  
    Compliance           -> ?  
    Consultation         -> ?  
    Opening              -> ?  
    Outbreak             -> ?  
    Pre-inspection       -> ?  
    Recall               -> ?  
    Re-inspection        -> followup  
    Repeat Re-inspection -> followup  
    Routine              -> routine  
  
##violations.csv <- No applicable file  
| LIVES            | City            |  
| ---------------- | --------------- |  
| **business_id**  | *Not Available* |  
| **date**         | InspectionDate  |  
| code             | *Not Available* |  
| description      | *Not Available* |  
This would need to be a different report that lists individual violations. The currently available files would not really fit for this report.  
  
##feed_info.csv <- *Static content with dynamic date*  
| LIVES                 | Content                             |  
| --------------------- | ----------------------------------- |  
| **feed_date**         | *Current Date*                      |  
| **feed_version**      | '1.0'                               |  
| **municipality_name** | 'Saint Louis'                       |  
| municipality_url      | 'http://healthspace.com/stlouis-mo' |  
| contact_email         | *Not Available*                     |  
Should have a static file that has the date updated at runtime before zipping.  
  
##legend.csv <- *Static file*  
  
| LIVES             | A      | B      | C      |  
| ----------------- | ------ | ------ | ------ |  
| **minimum_score** | 85     | 71     | 0      |  
| **maximum_score** | 100    | 84     | 70     |  
| **description**   | Pass   | Beware |        |  
Content in this file is static and does not need to be updated.  
Need a description for "C" grades. Need to confirm what grade is for score of 85.  
Will be included in zip and updated manually.  
  