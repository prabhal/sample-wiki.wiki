### Description  
The purpose of this API is to generate a pre-calculated set of values for each queried date that gives a count of properties and units that meet the request parameters.  
Property Count is the count of the Properties and Unit Count is the aggregate "Noofunits" attribute of each property
### Method
    GET
### Request  
***
**Headers**
* Content-Type: application/json
* Authorization: Bearer<access_token>  

**Query Parameters** 
 
 Parameter | Content | Description |
 --- | --- | --- |
 Username | String | | 
 Dates[] | List of dates | |
 Date_filter_type | 0/1 | 1->Range 0->Individual dates |  
 Filter_value_types | List of json Object | {"Managing Director": ["abc", "def"], "filter_field_type": "true"} |
 Same_store | Boolean | True/False |
***
### Response
***
* Status: Status code
* Result: Object with Key as dates
***
### Sample Request
    http://<portfolio-domain>/api/portfolio-count?Dates[]=06/30/2017&Dates[]=06/27/2017&Date_filter_type=1&Display_fields[]=Property%20Name&Display_field[]=Managing%20Director&Elan_id[]=3&Filter_field_values[]={"Managing Director":["Nancy Goldsmith", "JoLynn Scotch"], "filter_field_type": "true"}&Same_store=false
### Sample Response  
    {
        "Status": 0,
        "Result": {
            "06/29/2017": {
                "Property_Count": 363,
                "Unit_Count": 101609
            },
            "06/28/2017": {
                "Property_Count": 363,
                "Unit_Count": 101609
            },
            "06/30/2017": {
                "Property_Count": 363,
                "Unit_Count": 101609
            },
            "06/27/2017": {
                "Property_Count": 363,
                "Unit_Count": 101609
            }
        }
    }