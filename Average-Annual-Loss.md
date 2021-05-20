## Average Annual Loss Method

```python
AAL.get_summary(
    search_items, 
    location_type, 
    csv=False, 
    output_dir='/output',
    extra_param=None
)
```

The Average Annual Loss (AAL) API provides the US dollar value loss due to modeled flood risk for the location in 2020 and 2050 for residential properties. Property level queries can also append their own AVM, depth or building detail parameters to the query to receive the loss for those specific parameters.

For other location types it provides the number of residential properties with any loss and the average dollar value loss broken down by Flood Factor score.

This method returns an array of `AALSummaryProperty` or `AALSummaryOther` products for the given IDs and location_type. Optionally creates a csv file

(More information on the Average Annual Loss product can be found on the [Average Annual Loss Page on the First Street Foundation API Data Dictionary](https://docs.firststreet.dev/docs/aal))


## Arguments:
* **search_items:** `list/file of SearchItems`, parcels to retrieve average annual loss for.
* **location_type:** `string`, one of `{property, neighborhood, city, zcta, tract, county, cd, state}`, for the search item type.
* **csv:** `bool`, whether to create a CSV for the retrieved data.
* **output_dir:** `string`, location to output the created CSV (if `csv` is True).
* **extra_param:** `dict`, optional parameters to impact the AAL calculation. See the [AAL Calculator Page](https://github.com/FirstStreet/fsf_api_access_python/wiki/AAL-Calculator) for more details.

## Example (Command Line):
#### Call aal.get_summaryon a list of FSIDs
```bash
python -m firststreet -p aal.get_summary -s 511447411;80000002 -l property
python -m firststreet -p aal.get_summary -s "247 Water Street, New York, New York";"135 East 46th Street New York, New York" -l property
python -m firststreet -p aal.get_summary -s 37.16314,-76.55782;38.50303,-106.72863 -l property
python -m firststreet -p aal.get_summary -s 7924;1206631 -l neighborhood
python -m firststreet -p aal.get_summary -s 1982200;1935265;3958002 -l city
python -m firststreet -p aal.get_summary -s 50156;50158;43935 -l zcta
python -m firststreet -p aal.get_summary -s 19153004900;39061007100;39153531702 -l tract
python -m firststreet -p aal.get_summary -s 19163;19047;39027 -l county
python -m firststreet -p aal.get_summary -s 1901;3903;3915 -l cd
python -m firststreet -p aal.get_summary -s 19;39 -l state
```

#### Call aal.get_summary on a lat/lng or address
```bash
python -m firststreet -p aal.get_summary -s 37.16314,-76.55782;38.50303,-106.72863 -l county
python -m firststreet -p aal.get_summary -s "New York";"Ohio" -l state
```

#### Call aal.get_summary on a file of SearchItems
```bash
python -m firststreet -p aal.get_summary -s sample_property.txt -l property
python -m firststreet -p aal.get_summary -s sample_neighborhood.txt -l neighborhood
python -m firststreet -p aal.get_summary -s sample_city.txt -l city
python -m firststreet -p aal.get_summary -s sample_zcta.txt -l zcta
python -m firststreet -p aal.get_summary -s sample_tract.txt -l tract
python -m firststreet -p aal.get_summary -s sample_county.txt -l county
python -m firststreet -p aal.get_summary -s sample_cd.txt -l cd
python -m firststreet -p aal.get_summary -s sample_state.txt -l state

```

## Example (Python File):
```python
# Contents of sample.py
# Create a `FirstStreet` object.  
import firststreet
fs = firststreet.FirstStreet("api-key")

# Call aal.get_summary on a list of FSIDs
aal = fs.aal.get_summary(search_items=[511447411, 80000002], location_type="property", csv=True)
aal = fs.aal.get_summary(search_items=[7924, 1206631], location_type="neighborhood", csv=True)
aal = fs.aal.get_summary(search_items=[1982200, 1935265, 3958002], location_type="city", csv=True)
aal = fs.aal.get_summary(search_items=[50156, 50158, 43935], location_type="zcta", csv=True)
aal = fs.aal.get_summary(search_items=[19153004900, 39061007100, 39153531702], location_type="tract", csv=True)
aal = fs.aal.get_summary(search_items=[19163, 19047, 39027], location_type="county", csv=True)
aal = fs.aal.get_summary(search_items=[1901, 3903, 3915], location_type="cd", csv=True)
aal = fs.aal.get_summary(search_items=[19, 39], location_type="state", csv=True)

# Adjust the AAL calculations by providing the adjustments to the `extra_param` argument. Note: This is a WIP, and arguments provided are applied to every `search_item` at the moment.
aal = fs.aal.get_summary(search_items=[511447411, 80000002], location_type="property", csv=True, extra_param={"depths": [1, 2, 3]})
aal = fs.aal.get_summary(search_items=[511447411, 80000002], location_type="property", csv=True, extra_param={"avm": 1000000})
aal = fs.aal.get_summary(search_items=[511447411, 80000002], location_type="property", csv=True, extra_param={"basement": False, "avm": 1000000})

# Call location.get_summary on a lat/lng or address
aal = fs.aal.get_summary(search_items=[(37.16314,-76.55782)], location_type="county", csv=True)
aal = fs.aal.get_summary(search_items=["New York, New York"], location_type="city", csv=True)

# Call aal.get_summary on a file of SearchItems
aal = fs.aal.get_summary(search_items="sample_property.txt", location_type="property", csv=True)
aal = fs.aal.get_summary(search_items="sample_neighborhood.txt", location_type="neighborhood", csv=True)
aal = fs.aal.get_summary(search_items="sample_city.txt", location_type="city", csv=True)
aal = fs.aal.get_summary(search_items="sample_zcta.txt", location_type="zcta", csv=True)
aal = fs.aal.get_summary(search_items="sample_tract.txt", location_type="tract", csv=True)
aal = fs.aal.get_summary(search_items="sample_county.txt", location_type="county", csv=True)
aal = fs.aal.get_summary(search_items="sample_cd.txt", location_type="cd", csv=True)
aal = fs.aal.get_summary(search_items="sample_state.txt", location_type="state", csv=True)


# Adjust the AAL calculations by providing the adjustments to the `extra_param` argument. Note: This is a WIP, and arguments provided are applied to every item in the file of `search_item`.
aal = fs.aal.get_summary(search_items="sample_property.txt", location_type="property", csv=True, extra_param={"depths": [1, 2, 3]})
aal = fs.aal.get_summary(search_items="sample_property.txt", location_type="property", csv=True, extra_param={"avm": 1000000})
aal = fs.aal.get_summary(search_items="sample_property.txt", location_type="property", csv=True, extra_param={"basement": False, "avm": 1000000})
```

## Average Annual Loss Objects
### AALSummaryProperty
| Key | Type | Description | Example |
|-|-|-|-|
| fsid | str | First Street ID (FSID) is a unique identifier assigned to each location. | 392804911 |
| valid_id | bool | Whether the input FSID returned valid data from the server. | True |
| error | str | Error response from call. | FSID does not exist for requested location type. |
| annual_loss | Array[Dict]  | For residential properties, it provides the annual loss in US dollars due to flood risk as a [YearSummary] for the property by in 5 year increments from 2020 to 2050. The low, mid, high loss is returned as [YearData] within the associated year. Property level queries can also append their own AVM, depth or building detail parameters to the query to receive the loss for those specific parameters.                                                 | See below   |
| depth_loss  | Array[Dict] | Provides the loss in US dollars due to flood risk as a [DepthSummary] for the property by depth. The dollar loss is returned with the associated depth. 3cm, 15cm, or 31cm are returned automatically if no specific depth is appended to the query.  Losses are determined by using the USACE depth damage functions for Riverine and Surge flooding and a conservative depth damage function of Precipitation flooding developed by First Street Foundation. | See below |

### Annual Loss Dictionary
| Key  | Type                 | Description                                                                                | Example   |
|------|----------------------|--------------------------------------------------------------------------------------------|-----------|
| year | int                  | The year (2020, 2025, 2030, 2035, 2040, 2045, or 2050) the dollar loss was calculated for. | 2020      |
| data | dict  | Low, mid, and high data values | See below |

### Data Dictionary
| Key  | Type | Description                                                                                                                                        | Example |
|------|------|----------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| low  | int  | The loss in US dollars due to modeled flooding for the location for the associated year based on the low scenario of the RCP 4.5 emissions curve.  | 850     |
| mid  | int  | The loss in US dollars due to modeled flooding for the location for the associated year based on the mid scenario of the RCP 4.5 emissions curve.  | 875     |
| high | int  | The loss in US dollars due to modeled flooding for the location for the associated year based on the high scenario of the RCP 4.5 emissions curve. | 888     |

### Depth Loss Dictionary
| Key   | Type | Description                                                                                                                                                                                                                                                                                                            | Example |
|-------|------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| depth | int  | The depth in centimeters (3cm, 15cm, or 31cm are returned automatically if no specific depth is appended to the query) that the dollar loss was calculated for.                                                                                                                                                        | 3       |
| damage  | int  | The loss in US dollars due to modeled flooding for the location for the associated depth. Losses are determined by using the USACE depth damage functions for riverine and surge flooding. Damage due to precipitation flooding is given by a conservative depth damage function developed by First Street Foundation. | 875     |


***


### AALSummaryOther
| Key | Type | Description | Example |
|-|-|-|-|
| fsid | str | First Street ID (FSID) is a unique identifier assigned to each location. | 392804911 |
| valid_id | bool | Whether the input FSID returned valid data from the server. | True |
| error | str | Error response from call. | FSID does not exist for requested location type. |
| annual_loss | Array[Dict]  | For residential properties, it provides the annual loss in US dollars due to flood risk as a [YearSummary] for the property by in 5 year increments from 2020 to 2050. The low, mid, high loss is returned as [YearData] within the associated year. Property level queries can also append their own AVM, depth or building detail parameters to the query to receive the loss for those specific parameters.                                                 | See Annual Loss Area Dictionary below   |

### Annual Loss Area Dictionary
| Key          | Type                    | Description                                                                                                                                                   | Example   |
|--------------|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| year         | int                     | The year (2020 or 2050) the loss was calculated for.                                                                                                          | 2020      |
| totalLoss    | Dict  | See below | See below |
| count        | Dict  | See below | See below |
| floodFactor | array                   | The Flood Factor (1, 2, 3, 4, 5, 6, 7, 8, 9, or 10) that the count or average were calculated for. Note Flood Factors of 1 have $0 in loss associated with them. | 2         |

### Total Loss Dictionary
| Key  | Type | Description                                                                                                                                                           | Example |
|------|------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| low  | int  | The total US dollar loss for all properties with the associated Flood Factor level of risk in the location based on the low scenario of the RCP 4.5 emissions curve.  | 507     |
| mid  | int  | The total US dollar loss for all properties with the associated Flood Factor level of risk in the location based on the mid scenario of the RCP 4.5 emissions curve.  | 520     |
| high | int  | The total US dollar loss for all properties with the associated Flood Factor level of risk in the location based on the high scenario of the RCP 4.5 emissions curve. | 543     |

### Count Dictionary
| Key  | Type | Description                                                                                                                          | Example |
|------|------|--------------------------------------------------------------------------------------------------------------------------------------|---------|
| low  | int  | The count of properties with value loss due to flood risk in the location based on the low scenario of the RCP 4.5 emissions curve.  | 102     |
| mid  | int  | The count of properties with value loss due to flood risk in the location based on the mid scenario of the RCP 4.5 emissions curve.  | 108     |
| high | int  | The count of properties with value loss due to flood risk in the location based on the high scenario of the RCP 4.5 emissions curve. | 112     |