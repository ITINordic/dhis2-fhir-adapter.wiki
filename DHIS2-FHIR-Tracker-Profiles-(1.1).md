The content of these profiles is still preliminary and just examples will be given.

# Tracker Program Instance
The tracker program instance is mapped to the FHIR CarePlan resource. Additionally, there may be an FHIR EpisodeOfCare resource for this as well.

```xml
<CarePlan xmlns="http://hl7.org/fhir">
   <!-- Tracker program ID -->
   <instantiatesUri value="mX6zcwibxXG"/>
   <!-- The status of the tracker program instance -->
   <status value="active"/>
   <!-- Fixed required value that must not be changed -->
   <intent value="plan"/>   
   <!-- The patient (the tracked entity instance) -->
   <subject>
      <reference value="Patient/te-l2C0N9u2e5q-5f9ebdc9852e4c8387ca795946aabc35"/>
   </subject>
   <!-- The enrollment date -->
   <period>
      <start value="2019-06-24"/>
   </period>
   <!-- The incident date of the enrollment -->
   <created value="2019-06-24"/>
   <!-- The organisation unit to which this enrollment belongs to -->
   <author>
      <reference value="Organization/ou-QAsgboVXFjE-d0e1472a05e647c9b36bff1f06fec352"/>
   </author>      
</CarePlan>
```

# Tracker Program Stage Instance
The tracker program stage instance is mapped to the FHIR QuestionnaireResponse resource. At the moment for every program stage a program stage rule must be added. This will be simplified in a later phase so that there is one fall-back rule that can handle all program stages with default values. An example how to setup program stage rules can be found in the [Tracker Program with Vital Sign Wiki](https://github.com/dhis2/dhis2-fhir-adapter/wiki/Tracker-Program-with-Vital-Sign-(1.1)).

```xml
<QuestionnaireResponse xmlns="http://hl7.org/fhir">
  <!-- The reference to the enrollment to which this program stage instance belongs to -->
  <basedOn>
     <reference value="CarePlan/en-l2i0N9u7e5r-8f9ebdc9852e4c9997ca795946aabc35"/>
  </basedOn>
  <!-- The ID of the program stage to which this questionnaire response belongs to -->
  <questionnaire>a1i6N9y7e5s</questionnaire>
  <!-- The status of the program stage instance -->
  <status value="in-progress"/>
  <!-- The event date of the program stage instance -->
  <authored value="2019-06-13T10:03:52+02:00"/>
  <!-- The values of the data elements -->
  <item>
     <!-- The ID of the data element -->
     <linkId value="Uqsw1zEQuvF"/>
     <!-- The value of the data element -->
     <answer>
        <valueBoolean value="true"/>
     </answer>
  </item>
  <item>
     <linkId value="ig5JKHaq6Hl"/>
     <answer>
        <valueBoolean value="true"/>
     </answer>
  </item>
  <item>
     <linkId value="AK7NdpJlY96"/>
     <answer>
        <valueBoolean value="true"/>
     </answer>
  </item>
</QuestionnaireResponse>
```
