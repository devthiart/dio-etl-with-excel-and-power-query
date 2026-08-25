# Nintendo Package ETL Project

This project was developed during the DIO and Bradesco - GenAI, Data, and Cybersecurity bootcamp. It focuses on building a basic ETL workflow using Microsoft Excel and Power Query to extract, transform, and load a Nintendo package dataset.

## Project Overview

The main goal of this project is to demonstrate how to structure a simple ETL pipeline in Excel using real business data from a shipping and distribution scenario.

The source file contains package information such as:

- Game title
- Console
- Shipping date
- Region
- Order status
- E-commerce platform
- Stock quantity
- Unit price
- Total price
- Store manager
- Batch
- Age rating
- Publisher

## Dataset

The project includes two Excel files:

- [nintendo-sending-packages.xlsx](nintendo-sending-packages.xlsx): source/raw data extracted from the operational system
- [nintendo-packages-etl.xlsx](nintendo-packages-etl.xlsx): transformed and structured dataset after the ETL process

## ETL Process

### 1. Extraction
The dataset is loaded from a raw spreadsheet table named `SAP-EXTRACT`.

This step brings the operational data into Excel so it can be analyzed and cleaned.

### 2. Transformation
The transformation stage includes standardization and data preparation tasks such as:

- Removing unnecessary columns
- Cleaning text fields and trimming excess spaces
- Normalizing region names and game names
- Converting values to correct data types
- Calculating total price from unit price and stock quantity
- Standardizing date and status values
- Preparing the data for analysis and reporting

### 3. Loading
The cleaned and transformed dataset is saved in a final Excel workbook ready for reporting or further business analysis.

## Observed Data Structure

The extracted dataset includes fields such as:

- `Package Id`
- `Game`
- `Send Date`
- `Region`
- `Order Status`
- `E-commerce`
- `Stock Quantity`
- `Unit Price`
- `Store Manager`
- `Batch`
- `Age Rating`
- `Publisher`

This makes it possible to perform analysis related to:

- order status distribution
- shipping region performance
- product sales volume
- price analysis by game and region
- stock and batch tracking

## Tools Used

- Microsoft Excel
- Power Query
- Excel workbook transformation
- Data cleaning and shaping

## Learning Objectives

This project demonstrates key ETL concepts in a practical way:

- data extraction from source files
- data cleaning and standardization
- transformation for analysis readiness
- loading into a final structured dataset
- using Excel as a simple ETL tool in a data-driven workflow

## Project Purpose

This repository is a hands-on example of how ETL can be applied with Excel for business data processing. It is especially useful for understanding how raw operational data can be transformed into a cleaner, more valuable dataset for reporting and analysis.

## Notes

This project was created as part of a learning exercise within the DIO bootcamp track, showing how modern data concepts can be applied using familiar spreadsheet tools.

---

## Summary

This project is a practical ETL exercise in Excel that converts raw Nintendo shipping data into a cleaned and organized dataset suitable for analysis. It highlights the foundations of data engineering using a real-world business example.
