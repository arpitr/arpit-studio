---
title: "Guide to Implement Enterprise Search"
description: "A practical guide to enterprise search strategy, business KPIs, architecture, data ingestion and enrichment, search engines, and experience builders."
pubDatetime: 2024-03-03T00:00:00Z
author: "Arpit Rastogi"
featured: true
draft: false
tags:
  - enterprise-search
  - search-architecture
  - digital-transformation
  - machine-learning
  - solution-architecture
---

Adoption of digitization across enterprises has led to large amount of digital data available in both structured and unstructured format distributed across connected/disconnected systems. This makes discoverability of data with relevancy, accuracy and speed across multiple experiences a difficult task.

Search solutions on very high level can be broken down into broad categories.

1. **Conventional Search:** This is simple keyword match search, it can/can not be full text search. Essentially it matches search keyword with the content and generates the result.
2. **Smart Search:** This is advance search capability which uses Machine Learning(ML) for Natural Language Processing(NLP) which makes the search more collaborative, interactive and action oriented. An example implementation for this could be chat-GPT application. Search results in this case are not keyword match but they are AI compiled list of relevant documents or AI generated summary of result in context of search item.

Search function has to be think through the lens of Business Requirement to decide between the mentioned two approaches.

Here are some of the business KPIs which can help decide search approach going forward.

### 1. Data Sources

Enterprise can have multiple sources of data. It could be website running on a CMS, a CRM system, plethora of documents in cloud drives like google drive, one drive, cloud buckets like aws s3 bucket or azure blob storage. If ask is to have a unified central search engine which can facilitate search for both structured and unstructured data then we need robust search solution which we will discuss further.

### 2. Better Customer Search Experiences

Customer Experience for search can be measured in terms of relevancy, accuracy, how collaborative and interactive search is, time it saves for end user and action oriented results search can provide.

Let’s take some examples based on industry -

**Life science Industry:** Enterprise in this domains can be dealing with millions of scientific research journals and possibly a research scholar would like to know what has been done in past on a given topic, keyword search would just return results based on keyword match but those potentially will not follow the search context and hence scholar would have to spend more time digging into the documents, where smart search could be a good fit for this use to save time and provide more relevant results.

**Education Industry:** College/Universities offer multiple degree/non degree courses, however students find the program listing overwhelming and they need guided assistance. Smart search for program finder can help students with recommendations which suit the students most in context of their career level, experience and area of interest. On top of it self service chat bots can be built on top of these smart search engines which can be another channel for program finder for students.

Similar uses cases prevail in other industries like healthcare, media, non profit organizations working for a cause managing policies/procedures across regions in localised version.

### 3. Extend Search Experiences

Enterprise might be looking for a solution to have more experiences built around search other than traditional search implement. For example -

- To facilitate intranet search for internal users across all data(structured vs unstructured) of the organization.
- To have self service chatbots saving time for call agents by answering more relevant data.
- To have website search for external users.

### 4. Search Analytics

Search analytics would be insightful for any enterprise to understand their users better and drive gap what enterprise is offering vs what user is looking for. For example: tracking like top searches which ended up with no result, or mostly searched item/product.

Now, let’s talk about the how the recipe for the search solution should look like. Given we have identified the need to build a robust enterprise search solution which cuts through all the above four business KPIs, the key attributes to our solution would be-

1. **Time and cost to implement & maintain:** Whether we want to leverage a managed service or build a custom solution will require evaluation based on time, cost to build and maintain.
2. **Extendibility:** In future enterprise might need to add more data sources or need to extend search experience in context of other integrated systems.
3. **Data Privacy:** Based on nature of enterprise and regional privacy laws, the solution should consider compliance and data laws for example for healthcare, the solution should adhere to HIPAA compliance to store, process patient data.

So far we have considered Business KPIs, solution key attributes. Now, let’s define the realm of search architecture.

![Enterprise Search](@/assets/images/enterprise-search.png)

## Search Architecture

Search Architecture can be broken down into four stages.

### 1. Data Ingestion

Our search solution should provide easy data ingestion, if we use a managed search service and it should provide connectors for different data sources which can save development and testing time.

### 2. Data Preprocess

The service should provide a middle ware to allow to hook into data ingestion process which could be act as data enrichment layer. So for example the data type is image file and we need to run the image through an image recognition AI service to generate rich metadata for better discoverability of image asset or there is a pdf document which we need to tag based on content in the pdf, that will require to run the pdf through an OCR service to extract the text and decide the tag based on it or use case is to make the video, audio searchable based on transcription, this will require to run the video/audio through AI transcription service. Data generated during the processing stage would be ingested along with rest of source data.

### 3. Search Engine

This is the core of search functionality. While deciding on the search service we should consider if it’s going to provide keyword search or has ML capabilities to provide more relevant results and has incremental learning potential.

### 4. Search Experience Builder

Based on what service we are going with, this might/might not be a feature offered. Some of the service might offer API based integration where experience building responsibility will be on the service consumer whereas some of the more matured service providers are now offering experience builder which allow consumers to build search applications OOB which can run as standalone app or can be embedded into other systems.

AWS and Azure cloud providers offer ecosystem to setup these stages with combination of different services like for AWS lamda as middleware for data enrichment during data ingestion and integrated with AWS services like textract, trascribe, rekognition services. AWS Kendra as search engine service offering both smart search engine, experience builder and connectors for data sources.

Or it could be comination of custom services, connectors integrated with search engines like algolia or elastic.
