Welcome to my API documentation samples! 

# Table of Contents
1. [Introduction](#Introduction)
   - [What are the goals of the document?](#What-are-the-goals-of-the-document)
   - [What challenges did I face?](#What-challenges-did-I-face)
2. [JSON Documentation for a Pokemon Go Pokedex](#JSON-Documentation-for-a-Pokemon-Go-Pokedex)
3. [API REST Documentation](#API-REST-Documentation)
   - [Retrieve a list of customer complaints](##Retrieve-a-list-of-customer-complaints)
     - [Query Parameters](###Query-Parameters)
     - [Headers](###Headers)
     - [Sample Request](###Sample-Request)
     - [Response](###Response)
     - [Sample Response](###Sample-Response)
     - [Status Codes and Errors](###Status-Codes-and-Errors)
4. [Summary](#Summary)

# What are the goals of the document?

Pokedex: This documentation aims to show my ability to document raw json data into a table. The data was found [here](https://github.com/jdorfman/awesome-json-datasets#gaming).

Customer complaints: This documentation shows my ability to document API REST data. The data was found [here](https://catalog.data.gov/dataset/consumer-complaint-database).

# What challenges did I face?

Pokedex: I initially thought I was working on a Pokedex for a traditional Pokemon game, and then discovered it was for Pokemon GO instead. This means that the JSON content included some features I was unfamiliar with, and the documentation required much more googling and searching than I had anticipated. There are still some elements I would have to verify from the dev team, and these are marked in the Notes section.


# JSON Documentation for a Pokemon Go Pokedex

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

"Verify" means that the specific meaning of an element is unclear and I would ask the dev team to verify it. Particularly, the difference between elements "spawn_chance" and "avg_spawns" is unclear.

# API REST Documentation

_UNDER CONSTRUCTION!!!_

## Retrieve a list of customer complaints

Returns a list of consumer complaints detailing the date, product, issue, company's public response, company, state, and submission type.

GET https://www.consumerfinance.gov/data-research/consumer-complaints/search/

### Query Parameters

|Parameter|Description|Type|Required|Notes|
|---------|-----------|----|--------|-----|
|date_received_max|The most recent date|||Default|
|date_received_min|||||
|page|||||
|searchField|||||
|size|||||
|sort|||||
|tab|The method selected for how data is shown|string|Optional|Valid values: Trends, List, Map. Default is Trends.|

### Headers

|Header Name|Description|Required|Values|
|-----------|-----------|--------|------|

### Sample Request

GET https://www.consumerfinance.gov/data-research/consumer-complaints/search/?date_received_max=2023-10-03&date_received_min=2020-10-03&page=1&searchField=all&size=50&sort=relevance_desc&tab=List

### Response

|Element|Description|Type|Notes|
|-------|-----------|----|-----|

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

# Summary