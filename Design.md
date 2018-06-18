# Accommodare

## Problem Statement
Students who are planning to join colleges across the country and looking for accommodation nowadays either need to get in contact with leasing/housing community or they need to scroll through ads posted on social websites group like Facebook which can't be filtered according to their requirement. It makes process of finding accommodation quite cumbersome specially for international students for whom complete country is totally new. All students are in search of a platform which is free, helps in saving money via avoiding initial brokerage fee and saves time via providing them filters according to their requirements.  

## Target Audience
* Students who are looking permanent accommodation.
* Property owners who want to post there house on lease.
* Students who are on lease looking for flatmates.  
* Travelers looking for temporary accommodation.

## Solution Proposal
Accommodare will be a platform which will try to solve all these issue and will be dedicated for students and travelers. Where user can post housing for annual lease or post space available for how many people along with type of accommodation temporary or permanent and duration. It will provide filters to ease user search on basis of multiple factors including accommodation cost, size, type and user preferences like gender and nationality. Students will be able to search for accommodation on the basis of college they are joining and add filter according to their requirement.

## Data Sources
* [GoogleMaps](https://developers.google.com/maps/documentation/maps-static/intro)

## Class Diagram:
* [ClassDiagram](https://github.com/ViranchiPaliwal/Web-Development-Project/blob/master/Design/Classdiagram.png)

## Sequence Diagram:
* [Sequence Diagram](https://github.com/ViranchiPaliwal/Web-Development-Project/blob/master/Design/SequentialDiagram.png)
* [System to External Api Diagram](https://github.com/ViranchiPaliwal/Web-Development-Project/blob/master/Design/ExternalApiDiagram.png)

## Description
* Class diagram reflects complete architecture. There will be four types of user Admin, Owner, Tenant and Anonymous. Relationship between all the user has been reflected in upper half of sequential diagram. There are three domain objects including Property, Reviews and Address. Interaction between user model and domain object has been reflected in lower half of sequential diagram. To maintain clean interpretation external api interaction has been maintained separately, showing interaction between system and external google api. 