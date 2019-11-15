# Islamic Interbank Rate
> Daily weighted average of Islamic interbank deposit rates for various tenures. (Jan 2015-present)
### Usage
### islamicRate()
by latest

```
bnm.islamicRate()
```

### islamicRateDate(date)
by date. Date with format as defined by RFC 3339, section 5.6

```
bnm.islamicRateDate('yyyy-mm-dd')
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
    "overnight": 0,
    "1_week": 0,
    "1_month": 0,
    "3_months": 0,
    "6_months": 0,
    "1_year": 0
  }
}
```


### islamicRateYearMonth(year, month)
by year and month

```
bnm.islamicRateYearMonth('yyyy', 'mm')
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
      "overnight": 0,
      "1_week": 0,
      "1_month": 0,
      "3_months": 0,
      "6_months": 0,
      "1_year": 0
    }
  ]
}
```
