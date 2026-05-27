# DMP Ingestion

## Overview

This documentation describes how data can be ingested into DMP eco-system.

## Ingestion Options
Currently, only S3 is supported; this list may expand in the future.

- **[S3 ingestion](#s3-ingestion)**: upload to AWS S3 bucket.

## S3 Ingestion
Request an AWS IAM role and S3 bucket from DMP administration. Once granted, you may upload data into a specified location.

### Data Formats

- parquet
- csv

### Schema

| Field Name     | Data Type            | Description                         | Requirement                                                          |  
|----------------|----------------------|-------------------------------------|----------------------------------------------------------------------|  
| `id_type`      | String (partitioned) | id type, e.g. uu.cookie, idfa, aaid | **Required**                                                         |
| `user`         | String               | User ID                             | **Required**                                                         |
| `attribute`    | String               | Attribute name                      | **Required**                                                         |
| `value_string` | String               | Attribute value of string type      | **Optional (at least one `value_` field must be populated per row)** |
| `value_number` | Double               | Attribute value of number type      | **Optional (at least one `value_` field must be populated per row)** |
| `value_bool`   | Boolean              | Attribute value of boolean type     | **Optional (at least one `value_` field must be populated per row)** |
| `value_set`    | Array                | Attribute value of set/array type   | **Optional (at least one `value_` field must be populated per row)** |
| `value_map`    | Map                  | Attribute value of map type         | **Optional (at least one `value_` field must be populated per row)** |

Expected fields in the input are `id_type`, `user`, `attribute`, and one of the value fields depending on the data type.

Please note, `id_type` is partitioned. In the context of s3 it means documents should be organized into subdirectories by `id_type`, such as `/id_type=uu.cookie/`.
Some data processing engines (e.g. spark) have partition support by default.

### Input Example

| id_type (partitioned) | user   | attribute                     | value_string | value_number | value_bool | value_set             | value_map                |
|-----------------------|--------|-------------------------------|--------------|--------------|------------|-----------------------|--------------------------|
| idfa                  | user_A | osds_pred_age_quality         | 30-39        | null         | null       | null                  | null                     |
| idfa                  | user_A | osds_contextual_segment       | null         | null         | null       | null                  | {sports: 12, fitness: 4} |
| idfa                  | user_A | osds_pred_social_media_reach  | null         | null         | null       | [instagram, facebook] | null                     |
| idfa                  | user_A | osds_pred_bank_customer_reach | null         | null         | true       | null                  | null                     |
