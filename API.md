This page describes the pre-alpha version of the effechecka web api. This service in under developement. If you have any questions or issues, please [open an issue](../issues/new).

# Retrieve checklist
Retrieves (or requests) a checklist given spatio-taxonomic constraints. The checklist is ordered in decreasing frequency of occurrence..

##url pattern
```http://api.effechecka.org/checklist?taxonSelector=[taxon list]&wktString=[wkt string]&limit=[number of checklist items]```

where:
taxonSelector - comma separated list of focal taxa
wktString - a wktString that specifies a geographic area.
limit - number of checklist items to retrieve

## url example
http://api.effechecka.org/checklist?limit=20&taxonSelector=Aves%2CInsecta&wktString=ENVELOPE(-72.147216796875%2C-69.949951171875%2C43.11702412135048%2C41.49212083968776)&

## url example with multiple polygons
http://api.effechecka.org/checklist?limit=20&taxonSelector=Aves%2CInsecta&traitSelector=&wktString=GEOMETRYCOLLECTION%28POLYGON%20%28%28-72.147216796875%2041.492120839687786%2C%20-72.147216796875%2043.11702412135048%2C%20-69.949951171875%2043.11702412135048%2C%20-69.949951171875%2041.492120839687786%2C%20-72.147216796875%2041.492120839687786%29%29%2CPOLYGON%20%28%28-73.89404296875%2043.70577357323458%2C%20-73.553466796875%2042.841905375615426%2C%20-75.25634765625%2042.61593874499187%2C%20-75.43212890625%2043.18732209986729%2C%20-74.783935546875%2043.506895053350576%2C%20-73.89404296875%2043.70577357323458%29%29%29

## example response of checklist that is being generated:
```json
{
    "taxonSelector": "Aves,Insecta",
    "wktString": "ENVELOPE(-72.147216796875,-69.949951171875,43.11702412135048,41.49212083968776)",
    "status": "requested",
    "items": []
}
```

## example response of available checklist:
```json
{
    "taxonSelector": "Aves,Insecta",
    "wktString": "ENVELOPE(-72.147216796875,-69.949951171875,43.11702412135048,41.49212083968776)",
    "status": "ready",
    "items": [
        {
            "taxon": "Animalia|Arthropoda|Insecta|Hymenoptera|Halictidae|Augochlorella|Augochlorella aurata",
            "recordcount": 600
        },
        {
            "taxon": "Animalia|Arthropoda|Insecta|Hymenoptera|Halictidae|Agapostemon|Agapostemon virescens",
            "recordcount": 475
        },
        {
            "taxon": "Animalia|Arthropoda|Insecta|Hymenoptera|Halictidae|Lasioglossum|Lasioglossum pilosum",
            "recordcount": 357
        },
        {
            "taxon": "Animalia|Arthropoda|Insecta|Hymenoptera|Apidiae|Ceratina|Ceratina sp.",
            "recordcount": 343
        },
        {
            "taxon": "Animalia|Arthropoda|Insecta|Hymenoptera|Halictidae|Lasioglossum|Lasioglossum zephyrum",
            "recordcount": 316
        }
    ]
}
```
