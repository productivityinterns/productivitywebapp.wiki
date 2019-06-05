## Basic Operation 
* Read Forms
* Use Info provided to fill the forms (mapping)
* Save + Serve Forms
* Sign Forms (Maybe?)


# Flow
```
A unique process for collecting information for a specific business use
An action collects a set of inputs, criteria, and exports forms modified by assignments 

Copy the forms from the source flow to the new flow, and modify
Collect Criteria
Take Input
Assign values to forms
Save forms
Maybe send them to destinations
```
Check a for criteria -- 
take input
assign inpout to forms based on criteria
export forms

Fields: 
Input
Name
[]Forms
[]Assignment
[]Criteria -- filters that we will show the user and store values
[]Destination -- save to file>? Email? etc

# Survey
```
List of ecverything we ask the user
  -- Criteria
  -- Fields
  -- User who entered it
  -- When it was created
  -- Short text comments
```
Fields[]
User
When was it created
Comments -- brief description about this instance of the action

# Field
```
A single question i ask the user, as part of a survey. 
It may or may not be shown, based on filter criteria.
If remember is set to yes, we always try to auto fill the last answer to this for this user.
```
Kind -- text , datetunem currency, picklist, string, numeric
Prompt - Text shown to the user 
Id - Unique Identifier
Answer -- User input of type kind
Remember -- Do I save answers between imput / actions
Filter -- criteria 

# Filter
```
A filter is the name of a criteria, and a value to hceck.
If the value matches what was specified in the survey for the criteria, the filter passes.
The attached field or assignment will be shown / or will operate if the filter matches the value.
```
Name -- nane of the critera ot check
Value -- the value that must mathc


# Criteria
```
A up-front question asked to the user as part of a survey, that drives filters.

Names must be unique in a survey
```
Name -- short computer friendly tag
Prompt -- What we are asking them
Answers -- name/value pairs of strings that give valid options


# Assignment

A mapping of an input value to a form field
Inoput Field -- the field that name
Form FIeld -- the document's field  and the document
Filter -- If true, the assignment happens


# Form 
```
This is a document that is present at the path in path.

And will be modified by assignemnts.
```
A document of some kind that we are filling out using assignments bawed on input
Name -- friendly name of the form
Path -- file path where the form exists
Kind -- word, excel, odf, whatever
