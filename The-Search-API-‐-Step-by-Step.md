# Entry for Request - server.js

# Orchestrating Pipeline - search.service.ts
1. Request Validation
2. Compile Query
> a. Find Candidates (based on; Geo, Capacity & Hard Limits)
> b. Filter Availability
> c. (Optional) stayRules
> d. Get Pricing (total price, price per night & currency)
3. Rank Output
4. Paginate Output

# Request Validation - search.plan.ts
## Helper Functions
* Parse Date
> Missing C/I or C/O
> Check ISO 8601
* Parse Number
> Between min / max
> Missing or Invalid ? -> Default
* Parse Geo
> Validate Lat / Lon
* Extract Radius in KM
> default 5, clamped 1–500

## Build Frozen Plan
Adding the input into the following structure;
`
{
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
  }
`