# Search API Flow
## Request Validation - Zod 
* Long / Lat
* Radius (Default to 5KM)
* Check-in / Check-out 
* (Func) Calculate Nights 
* Adults & Children (Default to 1 Adult)
* pageSize (Default to 24)
* pageNumber (Default to 1)

### Pour into Immutable Search Plan
```ts
  const plan: SearchPlan = {
    geo,
    radius,
    checkInDate,
    checkOutDate,
    nights,
    adults,
    children,
    pageSize,
    pageNumber,
  };
```

## Build Single SQL Query
### 1. Candidate Stage
* PostGIS Geo Filter
   > Based on Lat, Lon & Radius, find available properties
   > Filter to 1 country

* Listing validity
   > Wether the property is active

* Type
   > Hotel, Apartment, Resort etc.

* Legal Limitations
   > Age
   > Origin

### 2. Filter Availability
* Date Check
  > Check whether the property is available between the C/I & C/O 
  > This is per room type 

### 3. Soft Filtering (optional user parameters)
* Pet rules
* Length-of-stay restrictions
* Property-specific constraints

### 4. Get Pricing
* Price per Night
* Mandatory extra's (-> pricing engine)
* Optional extra's
   > Breakfast
   > Other booked amenities or services

## Pricing engine
### a. Raw Cost
* Received details from DB Query

### b. User / Market rules
* Mandatory & Optional extra's
   > Fees calculated & added

* Rounding Policy
   > Setting rules in regards to rounding

### c. Taxes (indication) & regulator
* VAT / Sales tax
   > Dependent on; country, property type, stay length & host type

* Tourist / occupancy tax
* Cleaning tax
   > Based on country rules

### d. Guardrails
* Sanity checks

### Total output (Best estimate)
``` ts
type SearchResultItem = {
  property_id: string

  // What the user will pay for the stay itself
  total_excl_payment_fees: number

  breakdown: {
    nights: {
      subtotal: number
    }
    fees: {
      cleaning: number
      service: number
      guest: number
      other: number
      subtotal: number
    }
    taxes: {
      vat: number
      tourist: number
      other: number
      subtotal: number
    }

    // explicitly unresolved
    payment: {
      status: "pending"
    }
  }
}
```

## 5. Ranking (Business Logic)
### Private // Obscure

## 6. Pagination

## 7. Return results