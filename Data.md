Data collected through the QField app. See below for the tried-and-true paper data sheet, which this project attempted to digitize. 

There are two sets of fields, one for **subplots** and the other for **plants**. The unique subplot id (called `uuid`) is how they are linked. One subplot can link to many plants: 

<img width="250" alt="image" src="https://github.com/user-attachments/assets/9d1b2f7c-83e3-4510-a56f-c000142169f5" />

***

### Plant data collected
| field | note |
| ------------- | ------------- |
| fid | auto-generated |
| name | |
| cover_estimate | |
| date | |
| planted | |
| blooms | |
| saplings | |
| survey_uuid | this is a unique id for the subplot |
| scientific_name | |
| unsure | |
| photo | |
| note | |
| fruits | |
| seeds | |
| stump_sprout | |
| stem_count | |
| plant_status | |
| species_status | |


### Subplot data collected
| field | note |
| ------------- | ------------- |
| subplot_uuid | this is the unique identifier for the plot that links to plant data |
| transect | |
| subplot | |
| status | |
| bare_ground | |
| leaf_litter | |
| other_cover | |
| plant_cover | |
| pressures | |
| surveyors | |
| total_cover | |
| notes | |
| finished | |
| other_surveyors | |

***

### OG paper data sheet (as of 2024)

Note that data for subplots and individual plants are combined in the same row. An app needs to separate them to keep the data clean.

<img width="75%" alt="survey_worksheet" src="https://github.com/user-attachments/assets/a169be46-0afc-43da-a906-41b3804673bc" />

#### Re-thinking it for an app
<img width="75%" alt="image" src="https://github.com/user-attachments/assets/ee1e5e78-8891-4ece-a908-f7cbe55b096d" />
