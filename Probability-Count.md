## Probability Count Method

```python
probability.get_count(
    search_items, 
    location_type, 
    csv=False, 
    output_dir='/output'
)
```

Delivers the total count of properties with flood risk within the location broken down by depth threshold, return period and year.

This method returns an array of `ProbabilityCount` product for the given IDs. Optionally creates a csv file. 

(More information on the Probability Count product can be found on the [Probability Count Page on the First Street Foundation API Data Dictionary](https://docs.firststreet.dev/docs/probability-count))

## Arguments:
* **search_items:** `list/file of SearchItems`, **property** parcels to retrieve probability count for.
* **location_type:** `string`, one of `{neighborhood, city, zcta, tract, county, cd, state}`, for the search item type.
* **csv:** `bool`, whether to create a CSV for the retrieved data.
* **output_dir:** `string`, location to output the created CSV (if `csv` is True).

## Example (Command Line):
```bash
# Call probability.get_count on a list with 2 FSIDs
python -m firststreet -p probability.get_count -i 19;31 -l state

# Call probability.get_count on a file of SearchItems
python -m firststreet -p probability.get_count -f sample.txt -l state
```

## Example (Python File):
```python
# Contents of sample.py
# Create a `FirstStreet` object.  
import firststreet
fs = firststreet.FirstStreet("api-key")

# Call probability.get_count on a list with 2 state FSIDs
probability_count = fs.probability.get_count([19, 31], "state", csv=True)

# Call probability.get_count on a file of SearchItems
probability_count = fs.probability.get_count("sample.txt", "state", csv=True)
```

## Probability Count Objects
### ProbabilityCount Object
| Key | Type | Description | Example |
|-|-|-|-|
| fsid | int | First Street ID (FSID) is a unique identifier assigned to each location. | 392804911 |
| valid_id | bool | Whether the input FSID returned valid data from the server. | True |
| count | Array[dict] | The total count of properties with flood risk within the location broken down by depth threshold, return period and year. The low, mid, high count is returned as an array of dictionary within the associated threshold, return period and year. Available depth bins returned as an array of dict begin at 0-5cm of flooding (displayed as "0") and are provided in 5 cm increments up to 120-125cm of flooding (displayed as "120"). Everything with greater than 125cm of flooding is bulked together at 125. Depth bins are broken down by the following return periods as an array of dictionary - 500, 250, 100, 20, 5, and 2 years. The years available within the an array of dictionary model are 2020 and 2050. | See below |

### Count
| Key | Type | Description | Example |
|-|-|-|-|
| year | int | The year (2020 or 2050) the probability was calculated for. | 2020 |
| data | Array[dict] | A collection of Probability Count Data | See below |

### Probability Count Data
| Key | Type | Description | Example |
|-|-|-|-|
| returnPeriod | int | The return period (500, 100, 20, 5, or 2 years) that the depth was calculated for. 2 year return period is only available in coastal areas.| 500 |
| data | Array[dict] | A collection of Probability Bin Count Data | See below |

### Probability Bin Count Data
| Key | Type | Description | Example |
|-|-|-|-|
| threshold | string | The depth of flooding (in centimeters) that the probability was calculated for. Available depth bins begin at 0-5cm of flooding (displayed as “0”) and are provided in 5 cm increments up to 120-125cm of flooding (displayed as “120"). Everything with greater than 125cm of flooding is bulked together at 125. Flood depth is calculated at the lowest elevation of the building footprint (largest if more than 1 exists, or property centroid where footprint does not exist). | 0 |
| data | Dict | Depth Count Bin Data | See below |

### Depth Count Bin Data
| Key | Type | Description | Example |
|-|-|-|-|
| low | int | The total count of properties that exist in that return period and depth bin, based on the low scenario of the RCP 4.5 emissions curve. | 125 |
| mid | int | The total count of properties that exist in that return period and depth bin, based on the mid scenario of the RCP 4.5 emissions curve. | 150 |
| high | int | The total count of properties that exist in that return period and depth bin, based on the high scenario of the RCP 4.5 emissions curve. | 175 |