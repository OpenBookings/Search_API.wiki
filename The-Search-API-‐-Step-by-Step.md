# Entry for Request - server.js

# Orchestrating Pipeline - search.service.ts
1. Request Validation
2. Compile Query
   > a. Find Candidates (Geo, Capacity, Hard Limits)  
   > b. Filter Availability  
   > c. Apply Stay Rules (optional)  
   > d. Get Pricing (total, per night, currency)
3. Rank Output
4. Paginate Output

# Request Validation - search.plan.ts

## Helper Functions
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

## Build Frozen Plan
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