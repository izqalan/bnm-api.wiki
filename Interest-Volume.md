# Interest Volume
> Daily interbank money market rates and volumes of transactions according to tenure. (2015 - present)
### Usage
### interestVol()
by latest

```
bnm.interestVol()
```

### interestVolDate(date)
by date. Date with format as defined by RFC 3339, section 5.6

```
bnm.interestVolDate('yyyy-mm-dd')
```
#### Output
```
{
  "meta": {
    "last_updated": "2019-11-15T08:34:39Z",
    "total_result": 0,
    "product": "money_market_operations"
  },
  "data": {
    "product": "money_market_operations",
    "date": "2019-11-15",
    "overnight": 0,
    "1_week": 0,
    "1_month": 0,
    "3_months": 0,
    "6_months": 0,
    "1_year": 0,
    "other": 0
  }
}
```


### interestVolYearMonth(year, month)
by year and month

```
interestVolYearMonth('yyyy', 'mm')
```

#### Output
```
{
  "meta": {
    "last_updated": "2019-11-15T08:34:39Z",
    "total_result": 0,
    "product": "money_market_operations"
  },
  "data": [
    {
      "product": "money_market_operations",
      "date": "2019-11-15",
      "overnight": 0,
      "1_week": 0,
      "1_month": 0,
      "3_months": 0,
      "6_months": 0,
      "1_year": 0,
      "other": 0
    }
  ]
}
```
