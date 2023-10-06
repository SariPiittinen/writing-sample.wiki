Welcome to my API documentation samples! This is a part of my portfolio on technical writing.

# Table of Contents
1. [Introduction](#Introduction)
   - [What are the goals of the document?](#What-are-the-goals-of-the-document)
   - [What challenges did I face?](#What-challenges-did-I-face)
2. [JSON Documentation for a Pokemon GO Pokedex](#JSON-Documentation-for-a-Pokemon-GO-Pokedex)
3. [API REST Documentation](#API-REST-Documentation)
   - [Retrieve a list of customer complaints](#Retrieve-a-list-of-customer-complaints)
     - [Query Parameters](#Query-Parameters)
     - [Headers](#Headers)
     - [Sample Request](#Sample-Request)
     - [Response](#Response)
     - [Sample Response](#Sample-Response)
     - [Status Codes and Errors](#Status-Codes-and-Errors)
4. [Summary](#Summary)

# What are the goals of the document?

Pokedex: This documentation aims to show my ability to document raw JSON data into a table. It documents information about Pokemon in a Pokedex entry. The data was found [here](https://github.com/jdorfman/awesome-json-datasets#gaming).

Customer complaints: This documentation shows my ability to document API REST data. The aim is to present it clearly and correctly. The data was found [here](https://catalog.data.gov/dataset/consumer-complaint-database).

Still to come: potentially a section for documenting XML data.

# What challenges did I face?

Pokedex: I initially thought I was working on a Pokedex for a classic Pokemon game (because of how the data was named at the source), and then discovered it was for Pokemon GO instead. This means that the JSON content included some elements that required much more googling and searching than I had anticipated to describe them correctly. There are still some elements I would have to verify from the dev team, and these are marked in the Notes section.

Customer complaints: I did not have access to all the information, such as authorization and error codes, so the former I simply left a reference to and the latter I added some commonly used codes to. I also chose to leave one list of 90 valid values out of the documentation here due to its length. I would have listed them below the Response table.

Some comments on challenges are written with _italic text_ in a Notes section.

# JSON Documentation for a Pokemon GO Pokedex

Represents a Pokemon's entry in a Pokedex for Pokemon GO.

|Element|  |Description|Type|Notes|
|-------|--|-----------|----|-----|
|pokemon|  |Top level|pokemon data object||
| |id   |The Pokemon's ID|integer||
| |num  |The Pokemon's number|integer||
| |name |The Pokemon's name|string||
| |img  |URL source for the Pokemon's image|string|Format is http://www.serebii.net/pokemongo/pokemon/{num}.png where {num} is the Pokemon's number|
| |type |The Pokemon's elemental type|array of type values|Can have these values: "Bug", "Dragon", "Electric", "Fighting", "Fire", "Flying", "Ghost", "Grass", "Ground", "Ice", "Normal", "Poison", "Psychic", "Rock", "Water"|
| |height|The Pokemon's height|string|In meters|
| |weight|The Pokemon's weight|string|In kilograms|
| |candy|Dedicated candy that increases all the Pokemon's stats at once|string||
| |candy_count|How many candies it takes to evolve the Pokemon|integer||
| |egg|The distance the player needs to walk for the Pokemon's egg to hatch|string|In kilometers|
| |spawn_chance|The chance rate for the Pokemon to spawn|float||
| |avg_spawns|Average spawn rate for the Pokemon|integer|Verify|
| |spawn_time|For how long the Pokemon spawns at a spawn point, in minutes|string|Format is MM:SS|
| |multipliers|Multiplier for scaling the attributes of a Pokemon during an evolution|array of float values|Verify|
| |weaknesses|The Pokemon's elemental weaknesses|array of type values|Can have these values: "Bug", "Dragon", "Electric", "Fighting", "Fire", "Flying", "Ghost", "Grass", "Ground", "Ice", "Normal", "Poison", "Psychic", "Rock", "Water"|
| |next_evolution|The Pokemon's next evolutions|array of pokemon objects||

**Note:**

_"Verify" means that the specific meaning of an element is unclear and I would ask the dev team to verify it. Particularly, the difference between elements "spawn_chance" and "avg_spawns" is unclear._

# API REST Documentation

## Retrieve a list of customer complaints

Returns a list of consumer complaints with details on the date, product, issue, company, company's response, state and ZIP code, and submission type.

GET https://www.consumerfinance.gov/data-research/consumer-complaints/search/

### Query Parameters

|Parameter|Description|Type|Required|Notes|
|---------|-----------|----|--------|-----|
|date_received_max|The most recent date of the returned data.|string|Optional|Format is YYYY-MM-DD. Default is today's date.|
|date_received_min|The earliest date of the returned data.|string|Optional|Format is YYYY-MM-DD. Default is earliest date recorded.|
|page|The number of the returned page.|integer|Optional|Default is 1.|
|searchField|The search field request selected for the returned data.|string|Optional|Valid values: all, company, complaint_what_happened. Default is all.|
|size|The number of complaints returned on a page.|integer|Optional|Default is 25 complaints.|
|sort|The order in which complaints are returned.|string|Optional|Valid values: created_date_desc, created_date_asc, relevance_desc, relevance_asc. Default is relevance_desc.|
|tab|The method selected for how data is shown.|string|Optional|Valid values: Trends, List, Map. Default is Trends.|


**Notes:**
- **all** returns search results including all fields.
- **company** returns search results within the field of company name.
- **complaint_what_happened** returns search results within the field of consumer narration.
- **created_date_desc** returns the most recent complaints to the earliest.
- **created_date_asc** returns the earliest complaints to the most recent.
- **relevance_desc** returns the most relevant complaints to the least relevant.
- **relevance_asc** returns the least relevant complaints to the most relevant.

### Headers

|Header Name|Description|Required|Values|
|-----------|-----------|--------|------|
|Bearer|Access token.|Required|See Authorization section|
|Accept|The format of the returned data.|Optional|application/json|

### Sample Request

GET https://www.consumerfinance.gov/data-research/consumer-complaints/search/?date_received_max=2023-10-03&date_received_min=2020-10-03&page=1&searchField=all&size=50&sort=relevance_desc&tab=List

### Response

|Element|Description|Type|Notes|
|-------|-----------|----|-----|
|date_received|The date when the complaint was received.|string|Format is YYYY-MM-DD.|
|product|The product the consumer identified in the complaint.|string|Valid values: "Credit reporting, credit repair services, or other personal consumer reports", "Debt collection", "Checking or savings account", "Credit card or prepaid card", "Credit card", "Mortgage", "Money transfer, virtual currency, or money service", "Vehicle loan or lease", "Student loan", "Payday loan, title loan, or personal loan", "Payday loan, title loan, personal loan, or advance loan", "Prepaid card", "Debt or credit management".|
|sub_product|The sub-product the consumer identified in the complaint.|string|Valid values: "Credit reporting, credit repair services, or other personal consumer reports", "Debt collection", "Checking or savings account", "Credit card or prepaid card", "Credit card", "Mortgage", "Money transfer, virtual currency, or money service", "Vehicle loan or lease", "Student loan", "Payday loan, title loan, or personal loan", "Payday loan, title loan, personal loan, or advance loan", "Prepaid card", "Debt or credit management".|
|issue|The issue the consumer identified in the complaint.|string|Valid values: See Issue section.|
|sub_issue|The sub-issue the consumer identified in the complaint.|string|Valid values: See Issue section.|
|complaint_what_happened|The consumer's narrative of what happened.|string||
|company_public_response|How the company publically responded to the complaint.|string|Valid values: "Company has responded to the consumer and the CFPB and chooses not to provide a public response", "Company believes it acted appropriately as authorized by contract or law", "Company believes the complaint provided an opportunity to answer consumer's questions", "Company disputes the facts presented in the complaint", "Company believes the complaint is the result of a misunderstanding", "Company believes complaint caused principally by actions of third party outside the control or direction of the company", "Company believes complaint is the result of an isolated error", "Company believes complaint represents an opportunity for improvement to better serve consumers", "Company can't verify or dispute the facts in the complaint"|
|company|The company that the complaint is about.|string||
|state|The state provided by the consumer.|string|Format is two-letter state abbreviation|
|zip_code|The ZIP code provided by the consumer.|integer||
|tags|Tags for identifying complaints submitted by or on behalf of consumers.|string|Valid values: "Servicemember", "Older American", "Older American, Servicemember"|
|consumer_consent_provided|Whether the consumer's consent was provided for publishing the narrative.|string|Valid values: "Consent not provided", "Consent provided", "Other", "N/A", "Consent withdrawn"|
|submitted_via|How the complaint was submitted.|string|Valid values: "Web", "Phone", "Web referral", "Referral", "Postal mail", "Fax", "Email"|
|date_sent_to_company|The date when the complaint was set to the company.|string|Format is YYYY-MM-DD.|
|company_response|The company's response to the complaint.|string|Valid values: "In progress", "Closed with explanation", "Closed with non-monetary relief", "Closed with monetary relief", "Untimely response", "Closed without relief", "Closed with relief", "Closed"|
|timely|Whether the company gave a timely response.|string|Valid values: "Yes", "No", "N/A"|
|consumer_disputed|Whether the consumer disputed the response.|string|Valid values: "Yes", "No", "N/A"|
|complaint_id|The ID of the complaint.|integer||

**Notes:**

_The Issue section is not included in this portfolio due to its length. It would have 90 valid values._

### Sample response

```
{
"date_received": "2023-04-19", 
"product": "Checking or savings account", 
"sub_product": "Checking account", 
"issue": "Managing an account", 
"sub_issue": "Deposits and withdrawals", 
"complaint_what_happened": "",
"company_public_response": "Company has responded to the consumer and the CFPB and chooses not to provide a public response", 
"company": "BANK OF AMERICA, NATIONAL ASSOCIATION", 
"state": "MI", 
"zip_code": "48237", 
"tags": "Older American", 
"consumer_consent_provided": "N/A", 
"submitted_via": "Phone", 
"date_sent_to_company": "2023-04-19", 
"company_response": "Closed with explanation", 
"timely": "Yes", 
"consumer_disputed": "N/A", 
"complaint_id": "6862081"
},
```

### Status Codes and Errors

The following table lists the returned HTTP status codes.

|Code|Description|Notes|
|----|-----------|-----|
|200|OK|Complaints were successfully returned.|
|401|Unauthorized|Access token is invalid.|
|404|Not Found|The complaint ID is not valid.|

**Notes:**

_This information was not available to me, so I used some common error codes for the documentation sample._

# Summary

This portfolio has shown my skills in API documentation. As some of the notes show, the documentations are not perfect and could still be improved, but the ability to notice that is also a skill.