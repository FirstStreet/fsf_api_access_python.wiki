## FEMA NFIP Method

```python
fema.get_nfip(
    search_items, 
    location_type, 
    csv=False, 
    output_dir='/output'
)
```

Provides information on the number of policies, number of claims, amount of coverage, and amount paid on claims for buildings and contents as well as the increased cost of compliance for the location. 

This method returns an array of `FemaNfip` product for the given IDs and location_type. Optionally creates a csv file.

(More information on the FEMA NFIP product can be found on the [FEMA NFIP Page on the First Street Foundation API Data Dictionary](https://docs.firststreet.dev/docs/fema-nfip))

## Arguments:
* **search_items:** `list/file of SearchItems`, parcels to retrieve NFIP details for.
* **location_type:** `string`, one of `{zcta, tract, county, state}`, for the search item type.
* **csv:** `bool`, whether to create a CSV for the retrieved data.
* **output_dir:** `string`, location to output the created CSV (if `csv` is True).

## Example (Command Line):
```bash
# Call fema.get_nfip on a list with 2 state FSIDs
python -m firststreet -p fema.get_nfip -i 19;31 -l state

# Call fema.get_nfip on a file of SearchItems
python -m firststreet -p fema.get_nfip -f sample.txt -l state
```

## Example (Python File):
```python
# Contents of sample.py
# Create a `FirstStreet` object.  
import firststreet
fs = firststreet.FirstStreet("api-key")

# Call fema.get_nfip on a list with 2 state FSID
fema_nfip = fs.fema.get_nfip([19, 31], "state")

# Call fema.get_nfip on a file of SearchItems
fema_nfip = fs.fema.get_nfip("sample.txt", "state", csv=True)
```

## FemaNfip Objects
### LocationDetailProperty Object
| Key | Type | Description | Example |
|-|-|-|-|
| fsid | int | First Street ID (FSID) is a unique identifier assigned to each location. | 392804911 |
| claimCount | int | The total count of entries in the claims dataset for the location. The claims data is sourced from FEMA's release of anonymized claims data in March of 2019. For county and tract queries, the geography is matched to the FIPS code. For ZIP queries, the reported ZIP of the property is used. | 8 |
| policyCount | int | The total count of National Flood Insurance Program (NFIP) insurance policies for the location from the Federal Emergency Management Agency (FEMA) dataset. | 2 |
| buildingPaid | int | The total sum cost in US dollars paid on the claims related to buildings. The claims data is sourced from FEMA's release of anonymized claims data in March of 2019. For county and tract queries, the geography is matched to the FIPS code. For ZIP queries, the reported ZIP of the property is used. | 10000 |
| contentPaid | int | The total sum cost in US dollars paid on the claims related to the contents of buildings. The claims data is sourced from FEMA's release of anonymized claims data in March of 2019. For county and tract queries, the geography is matched to the FIPS code. For ZIP queries, the reported ZIP of the property is used. | 5000 |
| buildingCoverage | int | The total sum in US dollars of insurance coverage on buildings through National Flood Insurance Program (NFIP) insurance policies for the location. | 20000 |
| contentCoverage | int | The total sum in US dollars of insurance coverage on contents of buildings through National Flood Insurance Program (NFIP) insurance policies for the location. | 12350 |
| iccPaid | int | The total sum in US dollars paid on the Increased Cost of Compliance (ICC) claims for the location. ICC coverage is one of several flood insurances resources for policyholders who need additional help rebuilding after a flood. It provides up to $30,000 to help cover the cost of mitigation measures that will reduce the flood risk. | 1000 |
