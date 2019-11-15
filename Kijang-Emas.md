# Kijang Emas
> Daily trading prices of Malaysia gold bullion coin.
### Usage
### emas()
by latest

```
bnm.emas()
```

### emasByDate(date)
by date. Date with format as defined by RFC 3339, section 5.6

```
bnm.emasByDate('yyyy-mm-dd')
```
#### Output
```
{
  "meta": {
    "last_updated": "2019-11-15T08:34:39Z",
    "total_result": 0
  },
  "data": {
    "effective_date": "2019-11-15",
    "one_oz_buying": 0,
    "one_oz_selling": 0,
    "half_oz_buying": 0,
    "half_oz_selling": 0,
    "quater_oz_buying": 0,
    "quater_oz_selling": 0
  }
}
```


### emasByYearMonth(year, month)
by year and month

```
bnm.emasByYearMonth('yyyy', 'mm')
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
      "effective_date": "2019-11-15",
      "one_oz_buying": 0,
      "one_oz_selling": 0,
      "half_oz_buying": 0,
      "half_oz_selling": 0,
      "quater_oz_buying": 0,
      "quater_oz_selling": 0
    }
  ]
}
```
