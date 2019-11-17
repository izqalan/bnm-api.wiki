# Base Rates/BLR/Effective LR
> Current Base Rates and Base Lending Rates for retail loans or financing facilities and Indicative Effective Lending Rates for a standard housing loan/home financing offered by financial institutions.

### Usage
### baseRate()
by latest

```bnm.baseRate().then(response => console.log(response))```

#### Output
```
{
  "meta": {
    "last_updated": "2019-11-17T12:51:22Z",
    "total_result": 0,
    "effective_date": "2019-11-17"
  },
  "data": [
    {
      "bank_code": "string",
      "bank_name": "string",
      "base_rate": 0,
      "indicative_eff_lending_rate": 0,
      "base_lending_rate": 0
    }
  ]
}
```

### baseRate(bank_code)
by 8 characters of SWIFT code 

```bnm.baseRate().then(response => console.log(response))```

#### Output
```
{
  "meta": {
    "last_updated": "2019-11-15T08:45:03Z",
    "total_result": 0,
    "effective_date": "2019-11-15"
  },
  "data": [
    {
      "bank_code": "string",
      "bank_name": "string",
      "base_rate": 0,
      "indicative_eff_lending_rate": 0,
      "base_lending_rate": 0
    }
  ]
}

```
