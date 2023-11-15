# Diagram
![Database Schema](https://github.com/uoftblueprint/tces/assets/41130718/0ac0b79c-f1a7-4ffd-888b-f791640cee1a)

# Tables

## User
**Fields**
- id integer [primary key]
- first_name string [not null]
- last_name string [not null]
- email string [not null, unique]
- password binary [not null]
- salt binary [not null]

## Client
**Fields**
- id integer [primary key]
- owner user [not null]
- creator user [not null]
- name string
- email string
- phone_number string
- status string
- closure_date timestamp
- status_at_exit enum('active', 'closed_to_employed', 'closed_to_training', 'closed_to_no_results')
- status_at_3_months enum('active', 'closed_to_employed', 'closed_to_training', 'closed_to_no_results')
- status_at_6_months enum('active', 'closed_to_employed', 'closed_to_training', 'closed_to_no_results')
- status_at_12_months enum('active', 'closed_to_employed', 'closed_to_training', 'closed_to_no_results')

## Job Lead
**Fields**
- id integer [primary key]
- owner user [not null]
- creator user [not null]
- title string [not null]
- employer Employer [not null]
- compensation_min integer
- compensation_max integer
- employment_type enum('Full Time', 'Part Time', 'Casual', 'On-Call') [not null]
- hours_per_week integer
- noc integer
- expiration_date timestamp
- num_of_positions integer
- job_description string

## Employer
**Fields**
- id integer [primary key]
- owner user [not null]
- creator user [not null]
- name string
- legal_name string
- phone_number string
- fax string
- email string
- website string
- naics_code integer
- address string
- city string
- province string
- postal_code string
- secondary_address string
- secondary_city string
- secondary_province string
- secondary_postal_code string

## Employer Contact
**Fields**
- id integer [primary key]
- name string [not null]
- email string [not null]
- job_type string [not null]
- phone_number string [not null]
- alt_phone_number string

## Employer to Employer Contact
### One-to-Many conjunction table
**Fields**
- id integer [primary key]
- employer Employer [not null]
- employer_contact EmployerContact [not null]

## Employer to Job Leads
### One-to-many conjunction table
**Fields**
- id integer [primary key]
- employer Employer [not null]
- job_lead JobLead [not null]

## Timelines
TBD