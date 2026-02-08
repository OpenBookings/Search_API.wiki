# Search Query Pipeline

## 1. Entry Point
- **Validate query parameters**

## 2. Search Plan
- **Pour into immutable search plan**

---

# SQL Query Construction

### 1. Candidate Stage
- Initial candidate selection

### 2. Hard Filters
- Policy & rules:
  - Type
  - Radius
  - Age
  - Listing validity
  - etc.

### 3. Availability Filter
- Filter by availability

### 4. Soft Filters
- User parameters:
  - Score
  - Rating
  - Review score
  - Amenities
  - Accessibility
  - etc.

### 5. Pricing
- Get pricing:
  - Per night
  - Total

### 6. Ranking
- Apply **business logic ranking**

### 7. Pagination
- Implement pagination

---
# Results
- **Return the results**


## 1. Request Validation 
### Helper Functions
* Parse Date  
  > Missing check-in or check-out  
  > Validate ISO 8601  
  > Ensure check-out > check-in

* Parse Number  
  > Enforce min / max  
  > Missing or invalid → default

* Parse Geo  
  > Validate latitude / longitude

* Extract Radius (KM)  
  > Default: 5  
  > Clamp: 1–500

### Build Frozen Plan
Adding the input into the following structure;

```ts
  const plan: SearchPlan = {
    input,
    checkInDate,
    checkOutDate,
    nights,
    guests,
    page,
    pageSize,
    geo,
    radius,
    hasChildren,
    options: input.filters ? { ...input.filters } : undefined,
  };
```

## 2. Compile Query
### a. Find Candidates
* PostGIS Geo Filter
   > Based on Lat, Lon & Radius, find available properties
   > Filter to 1 country

* Capacity Filter
   > Check wether a property can host the guest count
   > Wether children are allowed (and how many)

* Hard Limit
   > Limiting the amount of properties being returned to 1000
   > (at override, the limit is 3000)

### b. Filter Availability
* Date Check
  > Check whether the property is available between the C/I & C/O 
  > This is per room type 

### c. Apply Stay Rules (optional)
* Pet rules
* Length-of-stay restrictions
* Property-specific constraints

### d. Get Pricing
* Price per Night
* Mandatory extra's (for pricing engine)
* Optional extra's
   > Breakfast
   > Other booked amenities or services

## 3. Pricing engine
### Raw Cost
* Receive details from DB Query

### User / Market rules
* Mandatory & Optional extra's
   > Fees calculated & added

* Rounding Policy
   > Setting rules in regards to rounding

### Taxes (indication) & regulator
* VAT / Sales tax
   > Dependent on; country, property type, stay length & host type

* Tourist / occupancy tax
* Cleaning tax
   > Based on country rules

### Guardrails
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