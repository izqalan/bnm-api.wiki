# Kuala Lumpur USD/MYR Reference Rate
> A reference rate that is computed based on weighted average volume of the interbank USD/MYR FX spot rate transacted by the domestic financial institutions and published daily at 3:30 p.m.
### Usage
### usdRate()
by latest

```
bnm.usdRate()
```

### usdRate(date)
by date. Date with format as defined by RFC 3339, section 5.6

```
bnm.usdRate('yyyy-mm-dd')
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
    "rate": 0
  }
}
```


### usdRateYearMonth(year, month)
by year and month.

```
bnm.usdRateYearMonth('yyyy', 'mm')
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
      "rate": 0
    }
  ]
}# 

```
