# PesaLib
Welcome to the PesaLib wiki!  

PesaLib is an unofficial NodeJS library for [M-Pesa](https://www.safaricom.co.ke/personal/m-pesa).

## Getting started
You will need to get a **consumer secret** and **consumer key** from the [developer portal](https://developer.safaricom.co.ke/).  

When testing, you can get **businessShortCode** and **passKey** from the [test credentials](https://developer.safaricom.co.ke/test_credentials) page.

## Example
```Typescript
// For Javascript use
// const PesaLib = require("pesa-lib").default;
import PesaLib from "pesa-lib";

const pesalib = new PesaLib(
  consumerKey,
  consumerSecret,
  businessShortCode,
  passKey,
  false // Use 'true' to change to live url.
);
```