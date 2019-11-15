# Daily FX Turnover
> Daily foreign exchange turnover for all currencies including interbank and customer deals.
### Usage
### fxTurnOver()
by latest

```
bnm.fxTurnOver().then(response => console.log(response))
```

### fxTurnOverByDate(date)
by date. Date with format as defined by RFC 3339, section 5.6

```
bnm.xchgRateCurrency('yyyy-mm-dd')
```
#### Output
```
{
  "meta": {
    "last_updated": "2019-11-15T08:34:38Z",
    "total_result": 0
  },
  "data": {
    "date": "2019-11-15",
    "total_sum": 0
  }
}

```


### fxTurnOverByYearMonth(year, month)
by currency, year and month

```
fxTurnOverByYearMonth('yyyy', 'mm')
```

#### Output
```
{
  "meta": {
    "last_updated": "2019-11-15T08:34:38Z",
    "total_result": 0
  },
  "data": [
    {
      "date": "2019-11-15",
      "total_sum": 0
    }
  ]
}

```
