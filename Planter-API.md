PlanterAPI

* addRecord(String field)
* addRecord(String field, String crop, double water, double height)
* getMostRecentRecord(String field) : FieldRecord
* getField(String field) : Field
* getAllFields() : Collection&lt;Field&gt;



Field

* String fieldName
* List&lt;FieldRecord&gt; records


FieldRecord

* String fieldName
* String crop
* double water
* double height

Planter (main application)
