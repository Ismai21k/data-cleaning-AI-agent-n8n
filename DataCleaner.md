# Workflow: DataCleaner

This document outlines the structure and flow of the "DataCleaner" workflow.

## Overview

The workflow is designed to fetch data from a MongoDB collection, clean it by removing null values, transform the data, and then insert the cleaned data back into a MongoDB collection.

## Nodes

The workflow consists of the following nodes:

### 1. Find documents

*   **Name:** Find documents
*   **Type:** `n8n-nodes-base.mongoDb`
*   **Details:** This node retrieves documents from the `data` collection in the MongoDB database.

![MongoDB](mongodb.png)

### 2. Test Data

*   **Name:** Test Data
*   **Type:** `n8n-nodes-base.n8nTrainingCustomerDatastore`
*   **Operation:** `getAllPeople`
*   **Details:** Retrieves customer data from the n8n training datastore.

![Test Data](testData.png)

### 3. Transform Data

*   **Name:** Transform Data
*   **Type:** `n8n-nodes-base.set`
*   **Details:** This node transforms the incoming data by setting the following fields:
    *   **Full Name:** `={{ $json.name }}`
    *   **Email:** `={{ $json.email }}`
    *   **Country:** `={{ $json.country }}`
    *   **ID:** `={{ $json.id }}`

![Data Transformation](datatransformation.png)

### 4. removing null values

*   **Name:** removing null values
*   **Type:** `n8n-nodes-base.if`
*   **Details:** This node checks for a specific condition in the data.
*   **Condition:** It checks if the `Country` field exists (`is not null`).

![Removing Null](removing-null.png)

### 5. convert document to array

*   **Name:** convert document to array
*   **Type:** `n8n-nodes-base.code`
*   **Details:** This node converts the JSON document into an array format.

![Convert to Array](array.png)

### 6. Insert documents

*   **Name:** Insert documents
*   **Type:** `n8n-nodes-base.mongoDb`
*   **Details:** This node inserts the cleaned and transformed data into the `data` collection in the MongoDB database.

![Insert Document](insertDocument.png)

## Connections

The nodes are connected in the following order:

1.  **When chat message received** -> **Test Data**
2.  **Test Data** -> **Transform Data**
3.  **Transform Data** -> **removing null values**
4.  **removing null values** -> **convert document to array**
5.  **convert document to array** -> **Insert documents**

## Workflow Settings

*   **Active:** No
*   **Execution Order:** v1
