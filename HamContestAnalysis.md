`HamContestAnalysis` comprises a set of tools for radio amateurs dedicated to analyze contest with the maximum detail. 

This library is divided into two main components: a collection of functions and classes that allow to easily download public logs and process them for further analysis, as well as a dashboard that provides the user not only with a general view of the contest, but also with the possibility to compare between different call signs and/or years.

# Run the dashboard locally

The dashboard can be run locally with the following command:

```bash
hamcontestanalysis dashboard contest-analysis
```

This command runds an API that can be viewed in http://localhost:8050/.

# Code snippets

## Load data

### Contest data

There are currently four contests supported: CQ WW (`cqww`), CQ WPX (`cqwpx`), IARU HF (`iaru`), and ARRL DX (`arrldx`). 
The following command shows how to load the data for a particular contest, year, mode and callsign into a `pandas` data frame.

```python
from hamcontestanalysis.data.cqww.storage_source import CabrilloDataSource

data = CabrilloDataSource(callsign="EF6T", year="2023", mode="cw").load()
```

A list with all the available call signs per contest, year, and category can be obtained with the following command: 

```python
from hamcontestanalysis.data.cqww.storage_source import CabrilloDataSource

list_of_callsigns = CabrilloDataSource._get_available_callsigns(year=2023, mode="cw")
```

### RBN data

Reverse Beacon data (RBN) can be loaded with the following command, either for a certain contest (only those supported), or for a custom date.

``` python
from datetime import date
from hamcontestanalysis.data.rbn.storage_source import ReverseBeaconRawDataSource

data_from_custom_date = ReverseBeaconRawDataSource(year=2024, mode="cw", dates=[date(2024, 4, 23)]).load()
data_from_contest = ReverseBeaconRawDataSource(year=2023, mode="cw", contest="cqww").load()
```

## Plots