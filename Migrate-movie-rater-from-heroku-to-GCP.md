## Background

Heroku cost $5 usd each month, we may try to migrate to GCP or AWS without any charge.

## Problem & Solution

### Background job not executed

- Problem
By using Google cloud run free version, the CPU was not always allocate, lead to the background job not executed.
We could use `google_cloud_run_v2_job` to solve it. However, some of the existing background job is using the memory in the main application. We need to move those memory to DB. (Maybe firebase or free Redis.)