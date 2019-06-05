## Basic Operation 
* Read Forms
* Use Info provided to fill the forms (mapping)
* Save + Serve Forms
* Sign Forms (Maybe?)


# Flow
```
A unique process for collecting information for a specific business use
An action collects a set of inputs, criteria, and exports forms modified by assignments 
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

# Input

A set of prompts to the user to collect data, and information about 
Fields[]
User
When was it created
Comments -- brief description about this instance of the action

# Fields

Kind -- text , datetunem currency, picklist, string, numeric
Prompt - Text shown to the user 
Id - Unique Identifier
Answer -- User input of type kind
Remember -- Do I save answers between imput / actions
Filter -- criteria 

# Filter

Name -- nane of the critera ot check
Value -- the value that must mathc


# Criteria

Name -- short computer friendly tag
Prompt -- What we are asking them
Answers -- name/value pairs of strings that give valid options


# Assignment

A mapping of an input value to a form field
Inoput Field -- the field that name
Form FIeld -- the document's field  and the document
Filter -- If true, the assignment happens


# Form 

A document of some kind that we are filling out using assignments bawed on input
Name -- friendly name of the form
Path -- file path where the form exists
Kind -- word, excel, odf, whatever
