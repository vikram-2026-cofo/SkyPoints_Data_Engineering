# SkyPoints_Data_Engineering
End-to-end data engineering pipeline for SkyPoints Airline Loyalty Program using snowflake

## Project Overview

This project implements a data engineering solution
for the SkyPoints Airline Loyalty Program.


## Technology Stack

- AWS S3
- AWS IAM
- Snowflake
- SQL
- Snowpipe
- Snowflake Streams and Tasks
- GitHub


## Project Objectives

- Ingest member profile flat files and redemption transaction JSON files.
- Create RAW, STAGING and country-specific target tables.
- Automate source file ingestion using AWS S3 and Snowpipe.
- Perform data cleansing and transformations.
- Calculate member age based on date of birth.
- Identify stale members when days since the last flight exceed 90 days.
- Load country-specific member tables.
- Implement latest-record-wins logic.
- Handle member migration between countries.
- Flatten semi-structured redemption JSON data.
- Establish relationships between redemption transactions and member profiles.
- Implement mandatory field, uniqueness and data quality validations.
- Support incremental data processing using Snowflake Streams and Tasks.
- Perform end-to-end pipeline validation.


## Data Pipeline Architecture

AWS S3 → Snowpipe → Raw Layer → Staging Layer → Country Target Tables

- Raw Layer: Stores source member profiles and redemption data.
- Staging Layer: Performs data cleansing, transformations, age calculation, stale member identification and JSON flattening.
- Target Layer: Stores the latest member profiles in country-specific tables.

## Repository Structure

| Script | Description |
|---|---|
| 01 | Environment setup |
| 02 | Stage and file format creation |
| 03 | Raw table creation |
| 04 | Storage integration |
| 05 | External stage creation |
| 06 | Snowpipe creation |
| 07 | Staging transformations |
| 08 | Member and redemption validation |
| 09 | Country target table creation |
| 10 | Country-specific target loading |
| 11 | Latest member and country migration testing |
| 12 | Data quality validations |
| 13 | End-to-end validation |
| 14 | Incremental processing |

## Execution Instructions

Execute the SQL scripts in numbered order from 01 to 14.
Configure AWS S3, IAM permissions and Snowflake storage integration before loading source files.
Confirm raw data ingestion before executing staging transformations.

## Business Rules

- Age is calculated using the date of birth and current date.
- A member is marked as stale when the last flight date exceeds 90 days in the past.
- Latest member profiles are identified using ROW_NUMBER and QUALIFY.
- Members are distributed into country-specific target tables.
- JSON redemption transactions are flattened and joined with member profiles using MEMBER_ID.

## Data Quality Validations

- Missing member IDs
- Duplicate member IDs
- Invalid dates
- Member and redemption relationship validation
- Country migration validation
- Record count reconciliation

## Incremental Processing

Snowflake Streams and Tasks are configured to process newly inserted raw records into staging tables every five minutes when new data is available.

## AI-Assisted Development

ChatGPT was used for solution design, SQL development, troubleshooting, test scenario preparation and documentation.


## Version Control

GitHub is used to maintain source code, SQL scripts,
sample data, test cases and project documentation.

## Project Status


## Project Status

- Core pipeline implementation completed.
- Initial sample data loading completed.
- Data quality validation queries implemented.
- Country migration test scenarios implemented.
- Streams and Tasks configured.
- End-to-end incremental processing validation done.
