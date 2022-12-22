The SegtnanQuestionnaireResponseResourceProvider implements read and update operations for the SegtnanQuestionnaireResponse resource. This class was implemented in the first iteration of development, and thus doesn't use all the helper functions implemented in FederatedDbHandler and DbConnection. The operations on the SegtnanQuestionnaireResponseResourceProvider class will also perform live transformations from the database table structure used in the Segtnan use-case to the FHIR-based SegtnanQuestionnaireResponse resource.

## Read

The read method is annotated by @Read() and receives the parameters theRequestDetails, which contains the tenant ID, and theId, which is the ID that is being requested.

First, a new SegtnanQuestionnaireResponse object is initialized.

```java
SegtnanQuestionnaireResponse retVal = new SegtnanQuestionnaireResponse();
```
A query is then sent to the federation to retrieve all objects with the given ID.
```java
String query = String.format("select * from new com.ibm.db2j.GaianTable('segtnan', 'with_provenance') T where uuid='%s'",
                 theId.getIdPart());

ResultSet rs = connect.createStatement().executeQuery(query);
```
The results are then iterated through.

### Result iteration
The first step in each iteration is error handling and determining if the result has the correct tenant ID.
```java
DbConnection dbConnection = dbHandler.getDbMap().get(rs.getString("gdb_node")+rs.getString("gdb_leaf").split("::")[0]);

String sourceList = dbConnection.sourceList;
boolean useAll = theRequestDetails.getTenantId().equals("all");
boolean correctNode = rs.getString("gdb_node").equals(dbConnection.node);
boolean correctSourceList = dbConnection.sourceList.equals(theRequestDetails.getTenantId());
if (!useAll && !(correctNode && correctSourceList)){
   continue;
}

if(rs.getString("UUID").equals("")){
   throw new ResourceNotFoundException(theId);
}
```

Next step is to raise a flag in case multiple matching IDs have been found when using the `all` tenant ID. This is done by checking the `multiple` boolean, which is set if a correct result has been found.
```java
if(multiple){
   Meta meta = retVal.getMeta().addTag("http://terminology.hl7.org/CodeSystem/common-tags","actionable","Actionable");
   retVal.setMeta(meta);
   return retVal;
}
```

Then, the result is transformed into the SegtnanQuestionnaireResponse resource, and populated on the SegtnanQuestionnaireResponse object initialized in the beginning. Most of these are trivial, as they use the extensions outlined in the [SegtnanQuestionnaireResponse](https://github.com/Segtnan/Brain-on-FHIR/wiki/SegtnanQuestionnaireResponse) section of the wiki. The interesting transformation in this case is the `answers` field in the database. In the Segtnan use-case, a simple JSON structure is used. However, in the FHIR base resource QuestionnaireResponse, further the structure has further requirements. Thus, transforming from the Segtnan structure to the FHIR structure is required. 

In order to generalize better, the `answers` field supports storing both the Segtnan use-case JSON structure, as well as the FHIR structure. The code determines which structure is used, and populates the SegtnanQuestionnaireResponse accordingly. In the case that the `answers` field uses the FHIR structure, the JSON string is simply used. In the case of the SegtnanQuestionnaireResponse structure, it is transformed into the FHIR structure using the `encodeJsonObj` method.
```java

retVal.setUUID(new IdType(rs.getString("UUID")));
retVal.setId(new IdType(rs.getString("UUID")));
retVal.setGroup(new IntegerType(rs.getInt("ZGROUP")));
retVal.setGroupID(new StringType(rs.getString("group_id")));
retVal.setLocation(new StringType(rs.getString("LOCATION")));
retVal.setDateOfTest(new DateType(rs.getDate("DATE_OF_TEST")));
retVal.setDateOfAnswer(new DateType(rs.getDate("DATE_OF_ANSWER")));

JSONObject obj = new JSONObject(rs.getString("answers"));
if(!obj.has("item")){
   QuestionnaireResponseItemComponent item = retVal.addItem();
   encodeJsonObj(obj,item, "");
} else {
   String input = rs.getString("answers");
   input = input.substring(0,1) + "\"resourceType\":\"QuestionnaireResponse\"," + input.substring(1);
   retVal.setItem(ctx.newJsonParser().parseResource(QuestionnaireResponse.class, input).getItem());
}


BooleanType diseaseStatus = new BooleanType();
if(Objects.equals(rs.getString("ZSTATUS"), "false")){
   diseaseStatus.setValue(false);
} else if (Objects.equals(rs.getString("ZSTATUS"), "true")) {
   diseaseStatus.setValue(true);
}
retVal.setDiseaseStatus(diseaseStatus);
```

The `encodeJsonObj` method recursively goes through all JSON elements in the Segtnan use-case JSON structure, and transforms each element into the according FHIR structure.
```java
private void encodeJsonObj(JSONObject obj, QuestionnaireResponseItemComponent main, String level){
   Iterator<String> keys = obj.keys();
   int nextLevel = 1;
   while(keys.hasNext()){
      String key = keys.next();
      Object value = obj.get(key);
      if (String.class.equals(value.getClass())) {
         QuestionnaireResponseItemComponent item = main.addItem();
         item.setText(key);
         item.setLinkId(level+(nextLevel++));
         QuestionnaireResponseItemAnswerComponent answer = item.addAnswer();
         answer.setValue(new StringType((String)value));
      } else if (Integer.class.equals(value.getClass())) {
         QuestionnaireResponseItemComponent item = main.addItem();
         item.setText(key);
         item.setLinkId(level+(nextLevel++));
         QuestionnaireResponseItemAnswerComponent answer = item.addAnswer();
         answer.setValue(new IntegerType((Integer)value));
      } else if (JSONArray.class.equals(value.getClass())){
         QuestionnaireResponseItemComponent item = main.addItem();
         item.setText(key);
         item.setLinkId(level+(nextLevel));
         encodeJsonArray((JSONArray)value, item, level+(nextLevel++)+".");
      } else if (JSONObject.class.equals(value.getClass())){
         QuestionnaireResponseItemComponent item = main.addItem();
         item.setText(key);
         item.setLinkId(level+(nextLevel));
         encodeJsonObj((JSONObject) value, item, level+(nextLevel++)+".");
      }
   }
}

/**
 * Parse json array.
 *
 * @param arr   the arr
 * @param main  the main
 * @param level the level
 */
private void encodeJsonArray(JSONArray arr, QuestionnaireResponseItemComponent main, String level){
   int nextLevel = 1;
   Iterator<Object> iter = arr.iterator();
   while(iter.hasNext()){
      Object value = iter.next();
      if (String.class.equals(value.getClass())) {
         QuestionnaireResponseItemComponent item = main.addItem();
         item.setLinkId(level+(nextLevel++));
         QuestionnaireResponseItemAnswerComponent answer = item.addAnswer();
         answer.setValue(new StringType((String)value));
      } else if (Integer.class.equals(value.getClass())) {
         QuestionnaireResponseItemComponent item = main.addItem();
         item.setLinkId(level+(nextLevel++));
         QuestionnaireResponseItemAnswerComponent answer = item.addAnswer();
         answer.setValue(new IntegerType((Integer)value));
      } else if (JSONArray.class.equals(value.getClass())){
         QuestionnaireResponseItemComponent item = main.addItem();
         item.setLinkId(level+(nextLevel));
         encodeJsonArray((JSONArray)value, item, level+(nextLevel++)+".");
      } else if (JSONObject.class.equals(value.getClass())){
         QuestionnaireResponseItemComponent item = main.addItem();
         item.setLinkId(level+(nextLevel));
         encodeJsonObj((JSONObject) value, item, level+(nextLevel++)+".");
      }
   }

}
```
As the last step in the iteration, the meta is updated with the tenant ID where the result was found, and the `multiple` flag is set to true, so all further iterations know that one result has already been found.

```java
Meta meta = new Meta().setSource(sourceList);
retVal.setMeta(meta);
multiple = true;
```

After all the iterations, the latest result is returned. 



## Update
The update method is annotated by @Update. It also takes theRequestDetails and theId as parameters like the read method, but in addition, it also takes theRawBody, which is the raw json string of the updated object in the request, as well as theEncodingEnum that signifies which encoding is used for the raw json string. 

The first step is finding the ID with the correct tenant and performing error handling.
```java
ArrayList<DbConnection> dbConnections = this.dbHandler.findConnection(theId.getIdPart(), FederatedDbHandler.ResourceType.SEGTNAN_QUESTIONNAIRE_RESPONSE, theRequestDetails.getTenantId());
if(dbConnections.size()>1){
   throw new UnprocessableEntityException();
}
if(dbConnections.size() == 0){
   throw new ResourceNotFoundException(theId);
}
```
Next, the `answers` field is extracted from the update object, and the correct JSON formatting is ensured.
```java
String answers = "";
if (jsonS.has("item")){
   if(((JSONObject)((JSONArray)jsonS.get("item")).get(0)).has("item")){
      answers = "{\"item\": " + jsonS.get("item").toString() + "}";
   } else {
      answers = jsonS.get("item").toString();
   }
}
```
Finally, the update query is constructed and sent to the federation.
```java
String query = String.format(
        "select * from new com.ibm.db2j.GaianQuery('update segtnan set " +
                "zgroup=%d," +
                "group_id=''%s''," +
                "zstatus=%d," +
                "location=''%s''," +
                "date_of_test=''%s''," +
                "date_of_answer=''%s''," +
                "answers=''%s''" +
                "where uuid=''%s''','with_provenance','SOURCELIST=%s') Q",
        sqr.getGroup().getValue(),
        sqr.getGroupID().getValue(),
        sqr.getDiseaseStatus().getValue() ? 1 : 0,
        sqr.getLocation().getValue(),
        format.format(sqr.getDateOfTest().getValue()),
        format.format(sqr.getDateOfAnswer().getValue()),
        answers,
        sqr.getUUID().getIdPart(),
        conn.sourceList);
try {
   ResultSet rss = conn.connection.createStatement().executeQuery(query);
```

