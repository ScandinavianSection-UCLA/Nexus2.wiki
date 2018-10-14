# Data Structures from TabViewer/model.js
This is an overview of how various display artifacts are structured. There are issues with the current data structure that will be updated in ver 3.0. 

## Fieldtrip Object 
| Fieldtrip Key     | Value             |
|-------------------|-------------------|
| end_date          | String            |
| fieldtrip_id      | Integer           |
| fieldtrip_name    | String            |
| people_visited    | {person : Object} |
| place_visited     | {place: Array}    |
| shapefile         | String            |
| start_date        | String            |
| stories_collected | {story: Array}    |

## People Object
| Person Key     | Value                  |
|----------------|------------------------|
| person_id      | Integer                |
| birth_date     | String                 |
| death_date     | String                 |
| fullbio        | String                 |
| intro_bio      | String                 |
| occupations    | { occupation : Array } |
| core_informant | Integer                |
| first_name     | String                 |
| full_name      | String                 |
| gender         | String                 |
| image          | String                 |
| last_name      | String                 |
| places         | Array                  |
| stories        | Array                  |

## Occupation Object
| Occupation Key  | Value   |
|-----------------|---------|
| occupation_id   | Integer |
| occupation_name | String  |

## Place Object
| Place Key        | Value                     |
|------------------|---------------------------|
| fieldtrips       | { fieldtrip_id: Integer } |
| latitude         | Float                     |
| longitude        | Float                     |
| name             | String                    |
| people           | [ { person: Object } ]    |
| place_id         | Integer                   |
| storiesCollected | [ Story_Objects ]         |

## Story Object
| Story Key                | Value                                                          |
|--------------------------|----------------------------------------------------------------|
| annotation               | String                                                         |
| bibliographic_info       | null / String                                                  |
| bibliographic_references | { reference : Array }                                          |
| danish_manuscript        | String                                                         |
| danish_publication       | String                                                         |
| english_manuscript       | String                                                         |
| english_publication      | String                                                         |
| etk_index                | {heading_danish: String, heading_english: String, id: Integer} |
| fielddiary_page_end      | String                                                         |
| fielddiary_page_start    | String                                                         |
| fieldtrip                | { id: Integer }                                                |
| full_name                | String                                                         |
| genre                    | { id: Integer, name: String }                                  |
| informant_first_name     | String                                                         |
| informant_full_name | String                 |
| informant_id        | Integer                |
| informant_last_name | String                 |
| keywords            | { keyword: Array }     |
| order_told          | Double                 |
| places              | { place: Object }      |
| publication_info    | String                 |
| stories_mentioned   | { story:Array }        |
| story_id            | Integer                |
| tango_indices       | { tango_index: Array } |