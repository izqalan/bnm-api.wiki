# USD/MYR Interbank Intraday Rate
> USD/MYR interbank intraday highest and lowest rate. Rates are obtained from the best U.S. dollar against Malaysian ringgit interbank highest and lowest dealt rates by commercial banks on the specific date.
### Usage
### intradayRate()
by latest

```
bnm.intradayRate()
```

### intradayRate(date)
by date. Date with format as defined by RFC 3339, section 5.6

```
bnm.intradayRate('yyyy-mm-dd')
```
#### Output
```
{
  "meta": {
    "last_updated": "2019-11-15T08:34:39Z",
    "total_result": 0
  },
  "data": {
    "date": "2019-11-15",
    "highest_rate": 0,
    "lowest_rate": 0
  }
}
```


### intradayRateYearMonth(year, month)
by year and month.

```
bnm.intradayRateYearMonth('yyyy', 'mm')
```

#### Output
```
{
  "meta": {
    "last_updated": "2019-11-15T08:34:39Z",
    "total_result": 0
  },
  "data": [
    {
      "date": "2019-11-15",
      "highest_rate": 0,
      "lowest_rate": 0
    }
  ]
}

```
