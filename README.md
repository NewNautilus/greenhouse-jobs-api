[Greenhouse Jobs API](https://apify.com/fantastic-jobs/greenhouse-jobs-api?fpr=data)

The perfect actor for job boards requiring backfill of high quality jobs for this ATS!
We scrape data from career sites using this ATS, covering thousands of companies. Jobs are stored in our database and enriched with AI and LinkedIn company profiles. Expired jobs are removed once per day.

The maximum number of jobs per run is 5,000. If you wish to go over this number, please reach out to us!

**Looking for jobs from multiple ats? Please check out our [Career Site Job Listing API](https://apify.com/fantastic-jobs/career-site-job-listing-api)**

- Do you love this Actor? Please leave a review!
- Any issues or feedback? [Please create an issue!](https://apify.com/fantastic-jobs/career-site-job-listing-api/issues/open)
- Missing an organization? Please let us know and we might be able to add it to the database

## Technical Details

- This Actor calls a database that includes career site jobs from this ATS, posted during the last 6 months.
- Our scrapers run continuously and new jobs are added to the database twice per hour after enrichment is complete
- Expired jobs are removed once per day
- All jobs in the database are unique based on their URL. However, organizations occasionally create duplicates themselves. More commonly, organizations sometimes create the same job listing for multiple cities or states. If you wish to create a rich and unique dataset, we recommend further deduplication on title + organization, or title + organization + locations
- BETA Feature. We extract useful job details from the description with an LLM. We are currently enriching over 99.9% of all jobs. Please note that our enrichment is a simple one-shot prompt on each job description, so there might be some errors.
- BETA Feature. We attempt to map every job to a LinkedIn Company profile, bringing in useful data like the number of employees, industry, and more. Please note that this enrichment is AI assisted, so there might be some errors. We've measured accuracy at 99%. Over 95% of jobs include LinkedIn Company data.
- We're currently building out our systems to identify jobs that have been changed after posting. Some ATS are already being checked and new ones are being added every week. Jobs that have been changed can be identified by the 'date_modified' and 'modified_fields' fields.
- Domain Derived. Since ATS platforms don't always include the domain or homepage of the company, we've developed a system to identify the company's domain. This can be very helpful to do further analysis and enrichments. The accuracy is ~98%

## FAQ

**Wait, this isn't a scraper?**

Technically, no, or yes?
We scrape all jobs in the backend, and you're accessing our database with scraped jobs with a small delay. This is a much more reliable system since we're targeting over 100,000 company career sites across multiple ATS platforms. This also allows us to enrich and derive data before sharing it with you, adding more value per job!

**I wish to retrieve only new jobs, is this possible?**

Please check out our [Career Site Job Listing API](https://apify.com/fantastic-jobs/career-site-job-listing-api)

**Can I see how many jobs will be returned for my query**
Not at the moment, please test with the free plan or create an issue and we'll have a look for you! Make sure to include all parameters.

**How can I retrieve a XML with the jobs from my latest run?**

- Follow the documentation to create a saved task: [https://docs.apify.com/platform/actors/running/tasks](https://docs.apify.com/platform/actors/running/tasks)
- Create a schedule for the task: [https://docs.apify.com/platform/schedules](https://docs.apify.com/platform/schedules)
- Copy the following endpoint to access the latest succesfull run from your scheduled task:

- Replace *task-id* with the the id of your task, which is the last string of characters in the task's url:
![Screenshot showing task ID location](https://images.apifyusercontent.com/lHv2cUUCPjvc5Algyyuv94BSlARgdsVVde2NbctX6FY/w:1800/cb:1/aHR0cHM6Ly9taGlxd3RlaHNtb3Jxd2V3eHZxeC5zdXBhYmFzZS5jby9zdG9yYWdlL3YxL29iamVjdC9wdWJsaWMvRmFudGFzdGljLUpvYnMvL1NjcmVlbnNob3QlMjAyMDI1LTA2LTIwJTIwMTEwOTQ3LnBuZw.webp)
- Replace *apiKey* with your api key. You can find your API key at 'Settings' --> 'API & Integrations'

`https://api.apify.com/v2/actor-tasks/*task-id*/runs/last/dataset/items?token=*apiKey*&format=xml&status=SUCCEEDED`

You can export in several formats, not just XML. Please see the documentation for more information:

[https://docs.apify.com/api/v2/actor-task-runs-last-get](https://docs.apify.com/api/v2/actor-task-runs-last-get)

[https://docs.apify.com/api/v2/dataset-items-get](https://docs.apify.com/api/v2/dataset-items-get)

## Input Parameters

### Maximum Jobs

The maximum number of jobs that can be retrieved in a single run. Must be between 200 and 5,000.

Please set the memory to 512 for runs above 2,000 jobs!

### Search Parameters

Our search parameters allow you to include or exclude jobs based on keywords. You may include :* for prefix matching (e.g., 'Soft:*' will match 'Software', 'Softball', etc.)

Location search uses phrase matching, so you must use the exact 'City, State/Region, Country' format. All locations use English names (e.g., 'Munich' not 'München', 'Bavaria' not 'Bayern'). For the UK, use the constituent country as the state (e.g., 'London, England, United Kingdom', 'Edinburgh, Scotland, United Kingdom'). For the US, use the full state name (e.g., 'New York, New York, United States', 'San Francisco, California, United States'). You can also search by just a country (e.g., 'United Kingdom') or a city (e.g., 'London'). Do not use abbreviations (NY, US, UK). If anything is unclear or you're unsure about the correct format for a location, please [create an issue](https://apify.com/fantastic-jobs/career-site-job-listing-api/issues/open).

WARNING. The description searches are VERY intensive and at risk of time-out. Please be very specific, limit your searches to a handful of keywords, and combine with one of the other searches, preferably titleSearch. If you receive errors while using descriptionSearch or descriptionExclusionSearch, please reach out to us. We're here to

- `titleSearch`: Terms to search in job titles
- `titleExclusionSearch`: Terms to exclude from job titles
- `locationSearch`: Terms to search in job locations
- `locationExclusionSearch`: Terms to exclude from job locations
- `descriptionSearch`: Terms to search in job descriptions (includes title)
- `descriptionExclusionSearch`: Terms to exclude from job descriptions (includes title)
- `organizationSearch`: Terms to search in organization names
- `organizationExclusionSearch`: Terms to exclude from organization names

### Domain Filter

Alternative for organizationSearch. Allows filtering on company domain instead of searching on name. Requires an exact match.

- `domainFilter`: Domains to include
- `domainExclusionFilter`: Domains to exclude

### Description Type

Type of description to fetch. Options:

- `text`: Plain text description
- `html`: HTML formatted description

### Remote

Filter for remote jobs only. Set to false to include all jobs. This filter is very sensitive and will include jobs that have 'remote' in the title, description, or location. Use AI Work Arrangement filter for more precise results.

### Remove Agency Jobs

- `removeAgency`: Filter out recruitment agencies

### AI Filters

- `includeAi`: BETA Feature: Include AI enriched fields. We enrich jobs with AI to retrieve relevant data from the job description. Please note that this performed with a one-shot prompt, so there might be some errors. We enrich over 99.9% of all jobs.
- `aiEmploymentTypeFilter`: BETA Feature: Filter by employment type. Available options: `FULL_TIME`, `PART_TIME`, `CONTRACTOR`, `TEMPORARY`, `INTERN`, `VOLUNTEER`, `PER_DIEM`, `OTHER`
- `aiWorkArrangementFilter`: BETA Feature: Filter by work arrangement. Remote OK = remote with an office available. Remote Solely = remote with no office available. Include both to include all remote jobs. Available options: `On-site`, `Hybrid`, `Remote OK`, `Remote Solely`
- `aiHasSalary`: BETA Feature: Filter for jobs with salary information only. Set to false to include all jobs. Results include jobs that have either an AI enriched salary or a raw salary (discovered in the job posting schema).
- `aiExperienceLevelFilter`: BETA Feature: Filter by years of experience. Available options: `0-2`, `2-5`, `5-10`, `10+`
- `aiVisaSponsorshipFilter`: BETA Feature: Filter for jobs offering visa sponsorship only. Set to false to include all jobs.
- `aiTaxonomiesFilter`: BETA Feature: Filter by AI taxonomies. This filter is quite broad.
Available options: Technology, Healthcare, Management & Leadership, Finance & Accounting, Human Resources, Sales, Marketing, Customer Service & Support, Education, Legal, Engineering, Science & Research, Trades, Construction, Manufacturing, Logistics, Creative & Media, Hospitality, Environmental & Sustainability, Retail, Data & Analytics, Software, Energy, Agriculture, Social Services, Administrative, Government & Public Sector, Art & Design, Food & Beverage, Transportation, Consulting, Sports & Recreation, Security & Safety
- `aiTaxonomiesPrimaryFilter`: BETA Feature: Filter by primary AI taxonomy. This filter will select jobs based on their primary AI Taxonomy
- `aiTaxonomiesExclusionFilter`: BETA Feature: Exclude jobs by AI taxonomies.

### LinkedIn Filters

- `includeLinkedIn`: BETA Feature: Include LinkedIn company data. We use AI to map each job to a LinkedIn organization. This is a beta so there might be some errors. We map over 95% of all jobs with 99% accuracy.
- `liIndustryFilter`: BETA Feature: Filter by LinkedIn industries. You can find an overview on our website: [LinkedIn Industries](https://fantastic.jobs/article/linkedin-industries)
- `liOrganizationEmployeesLte`: BETA Feature: Maximum number of employees in the company. Must be greater than or equal to 0.
- `liOrganizationEmployeesGte`: BETA Feature: Minimum number of employees in the company. Must be greater than or equal to 0.

## Output Schema

### **Output Fields**

| Name | Description | Type |
| --- | --- | --- |
| id | The job's internal ID. Used for expiration | text |
| title | Job Title | text |
| organization | Name of the hiring organization | text |
| organization_url | URL to the organization's page | text |
| organization_logo | URL to the organization's logo | text |
| date_posted | Date & Time of posting | timestamp |
| date_created | Date & Time of indexing in our systems | timestamp |
| date_validthrough | Date & Time of expiration, is null in most cases | timestamp |
| locations_raw | Raw location data, per the [Google for Jobs requirements](https://developers.google.com/search/docs/appearance/structured-data/job-posting#job-posting-definition) | json[] |
| locations_alt_raw | Complimentary raw location field for ATS with limited location data, currently only in use for Workday | text[] |
| locations_derived | Derived location data, which is the raw data (locations_raw or location_requirements_raw) matched with a database. This is the field where you search locations on. | text[] [{city, admin (state), country}] |
| location_type | To identify remote jobs: 'TELECOMMUTE' per the [Google for Jobs requirements](https://developers.google.com/search/docs/appearance/structured-data/job-posting#job-posting-definition) | text |
| location_requirements_raw | Location requirement to accompany remote (TELECOMMUTE) jobs per the [Google for Jobs requirements](https://developers.google.com/search/docs/appearance/structured-data/job-posting#job-posting-definition). | json[] |
| salary_raw | raw Salary data per the [Google for Jobs requirements](https://developers.google.com/search/docs/appearance/structured-data/job-posting#job-posting-definition) | json |
| employment_type | Types like 'Full Time", "Contract", "Internship" etc. Is an array but most commonly just a single value. | text[] |
| url | The URL of the job, can be used to direct traffic to apply for the job | text |
| source | the source ATS or career site | text |
| source_type | either 'ats' or 'career-site' | text |
| source_domain | the domain of the career site | text |
| description_text | plain text job description - if included | text |
| description_html | raw HTML job description - if included | text |
| cities_derived | All cities from locations_derived | json[] |
| regions_derived | All regions/states/provinces from locations_derived | json[] |
| countries_derived | All countries from locations_derived | json[] |
| timezones_derived | Timezones derived from locations_derived | json[] |
| lats_derived | lats derived from locations_derived | json[] |
| lngs_derived | lngs derived from locations_derived | json[] |
| remote_derived | jobs flagged as remote by inclusion of the word 'remote' in title, description, raw location, and the offical google jobs 'TELECOMMUTE' schema | bool |
| date_modified | Date & Time of job modifcation being discovered and parsed in our database | timestamp |
| modified_fields | The fields that have been modified during our job modification checks |  |
| domain_derived | We use AI to discover the domain of the employer's main website. The accuracy of this field is ~98% | text |

### **AI Output Fields**

BETA Feature

Set include_ai to true to include the fields in this table
These fields are derived from the text with an LLM and might contain mistakes.

| Name | Description | Type |
| --- | --- | --- |
| ai_salary_currency | The salary currency | text |
| ai_salary_value | The salary value, if there's a single salary with no salary range | numeric |
| ai_salary_minvalue | The salary minimum salary in a range | numeric |
| ai_salary_maxvalue | The salary maximum salary in a range | numeric |
| ai_salary_unittext | If the salary is per HOUR/DAY/WEEK/MONTH/YEAR | text |
| ai_benefits | An array with other non-salary benefits mentioned in the job listing | text[] |
| ai_experience_level | years of experience required, one of: 0-2, 2-5, 5-10, or 10+ | text |
| ai_work_arrangement | Remote Solely/Remote OK/Hybrid/On-site. Remote solely is remote without an office available, Remote OK is remote with an optional office. | text |
| ai_work_arrangement_office_days | when work_arrangement is Hybrid, returns the number of days per week in office | bigint |
| ai_remote_location | When remote but only in a certain location, returns the location | text[] |
| ai_remote_location_derived | Derived remote location data, which is the raw data (ai_remote_location) matched with a database of locations. This is the same database as the locations_derived field. | text[] |
| ai_key_skills | An array of key skills mentioned in the job listing | text[] |
| ai_hiring_manager_name | If present, the hiring manager name | text |
| ai_hiring_manager_email_address | If present, the hiring manager's email address | text |
| ai_core_responsibilities | A 2-sentence summary of the job's core responsibilities | text |
| ai_requirements_summary | A 2-sentence summary of the job's requirements | text |
| ai_working_hours | The number of required working hours. Defaults to 40 if not mentioned | bigint |
| ai_employment_type | One or more employment types as derived from the job description: FULL_TIME/PART_TIME/CONTRACTOR/TEMPORARY/INTERN/VOLUNTEER/PER_DIEM/OTHER | text[] |
| ai_job_language | The language of the job description | text |
| ai_visa_sponsorship | Returns true if the job description mentions Visa sponsorship opportunities | boolean |
| ai_keywords | An array of AI extracted keywords from the job description | text[] |
| ai_taxonomies_a | An array of AI assigned taxonomies for the job | text[] |
| ai_education_requirements | An array of AI extracted education requirements from the job description | text[] |

### **LinkedIN Company Output Fields**

BETA Feature

Set include_li to true to include the fields in this table
These fields are matched to the job company with AI and might contain mistakes.

| Name | Description | Type |
| --- | --- | --- |
| linkedin_org_employees | the number of employees within the job's company according to LI | int |
| linkedin_org_url | url to the company page | text |
| linkedin_org_size | the number of employees within the job's company according to the company | text |
| linkedin_org_slogan | the company's slogan | text |
| linkedin_org_industry | the company's industry. This is a fixed list that the company can choose from, so could be useful for classification. Keep in mind that this is in the language of the company's HQ | text |
| linkedin_org_followers | the company's followers on LI | int |
| linkedin_org_headquarters | the company's HQ location | text |
| linkedin_org_type | the company's type, like 'privately held', 'public', etc | text |
| linkedin_org_foundeddate | the company's founded date | text |
| linkedin_org_specialties | a comma delimited list of the company's specialties | text[] |
| linkedin_org_locations | the full address of the company's locations | text[] |
| linkedin_org_description | the description of the company's linkedin page | text |
| linkedin_org_recruitment_agency_derived | If the company is a recruitment agency, true or false. We identify this for each company using an LLM. The accuracy may vary and job boards might be flagged as false. | bool |
| linkedin_org_slug | The slug is the company specific part of the url. For example the slug in the following url is 'tesla-motors': [https://www.linkedin.com/company/tesla-motors/](https://www.linkedin.com/company/tesla-motors/) | text |