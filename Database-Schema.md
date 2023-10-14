# Diagram
![Database Schema](https://github.com/uoftblueprint/tces/assets/41130718/4adb07bd-1ac3-4e6c-b926-c324e819b02f)

# Tables

## Users
**Fields**
- id
- first_name
- last_name
- email
- password

## Clients
**Fields**
- id
- owner
- creator
- first_name
- last_name
- email
- phone_number
- status
- closure_data
- time_since_closure
- status_at_exit
- status_at_3_months
- status_at_6_months
- status_at_12_months

## Job Leads
**Fields**
- id
- owner
- creator
- title
- employer
- compensation
- job_type
- hours_per_week
- noc_code
- expiration_date
- job_description

## Employers
**Fields**
- id
- owner
- creator
- name
- phone_number
- fax
- email
- website
- naics_code
- address
- contacts

## Timelines
TBD