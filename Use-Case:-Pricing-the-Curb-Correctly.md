_Note: this is a specific implementation of use case from the [CDS Examples](https://github.com/openmobilityfoundation/curb-data-specification/wiki/CDS-Examples) page._

This example supports the CDS use case **"Price the curb correctly."** It shows how the Curb Data Specification (CDS) can be used to monitor curb utilization, evaluate parking demand, and adjust pricing policies using occupancy aggregates derived from curb events. Street names and occupancy values are illustrative.

CDS describes the curb with six objects, starting with the parent grouping:

- **Curb Area**: the parent grouping of zones, here "Business Corridor"
- **Curb Zone**: one stretch of curb on one block face under one set of rules. The zone references policies and is associated with curb activity.
- **Curb Space**: one marked parking space inside a zone.
- **Curb Policy**: the rules, meaning who may do what, when, and at what price. A zone references one or more policies.
- **Curb Events**: records describing activity at the curb, such as vehicle arrivals, departures, parking sessions, and payments.
- **Aggregates**: summarized metrics derived from curb events over a defined period, such as occupancy, revenue, turnover, and dwell time.

## The Two Corridors

**Corridor A (Main Street)** consists of several paid parking curb zones with a parking rate of **$2/hour**. Occupancy aggregates generated from curb events show an average occupancy of **90%**.

**Corridor B (Broadway Avenue)** consists of similar paid parking curb zones operating under the same parking policy. The parking rate is also **$2/hour**, but occupancy aggregates show an average occupancy of only **50%**. This corridor is adjacent to Corridor A.

Despite having identical parking policies and pricing, demand is concentrated on Corridor A, while Corridor B has substantial unused capacity.

## Policy Goal: Balancing Utilization

The city seeks to maintain occupancy levels that maximize access while preserving availability. Using occupancy aggregates generated from curb events, staff identify that Corridor A is operating well above the desired occupancy range while Corridor B is operating below it.

These aggregate metrics help the city understand how curb demand is distributed and where policy changes may improve utilization.

## Policy Adjustment: Rate Increases

To better balance demand, the city updates the curb policies associated with Corridor A.

- **Corridor A:** parking rate increases from **$2/hour** to **$3/hour**
- **Corridor B:** parking rate remains **$2/hour**

The updated pricing information is represented through CDS curb policies and published to curb management systems and applications.

As drivers respond to the pricing change, new curb events continue to be collected and summarized into occupancy aggregates.

## Result

Several weeks after the policy change, the city reviews updated occupancy aggregates.

- **Corridor A:** average occupancy decreases from **90%** to **78%**
- **Corridor B:** average occupancy increases from **50%** to **72%**

The utilization of both corridors becomes more balanced. Drivers experience improved parking availability on Corridor A, while previously underutilized spaces on Corridor B receive greater use.

This example demonstrates how CDS supports data-driven curb pricing. By combining **Curb Policies**, **Curb Events**, and **Aggregates**, cities can monitor demand, evaluate pricing strategies, and make policy adjustments that improve curb access, utilization, and revenue outcomes.

# Sample API responses

Each example is a response from the CDS server. Identifiers, locations, and times are consistent
across all of them, so the zones, spaces, and policies cross-reference.

## 1. `GET /curbs/areas`: two unique corridors of curb zones

The curb area response defines Corridor A and Corridor B as larger geographic groupings. Each area contains the relevant sample curb zone used throughout the example.

```JSON
{
  "areas": [
    {
      "curb_area_id": "7b03ef54-194f-4d7a-a9f1-52b945fa52d1",
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [-79.3895, 43.6510],
            [-79.3875, 43.6510],
            [-79.3875, 43.6520],
            [-79.3895, 43.6520],
            [-79.3895, 43.6510]
          ]
        ]
      },
      "name": "Main Street Corridor A",
      "published_date": 1767247200000,
      "last_updated_date": 1767247200000,
      "curb_zone_ids": [
        "003aa310-e7e2-5500-b395-c4e77c512918"
      ]
    },
    {
      "curb_area_id": "6b84aa91-4ee6-482d-87ff-b1e474f3ad91",
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [-79.3874, 43.6510],
            [-79.3854, 43.6510],
            [-79.3854, 43.6520],
            [-79.3874, 43.6520],
            [-79.3874, 43.6510]
          ]
        ]
      },
      "name": "Broadway Avenue Corridor B",
      "published_date": 1767247200000,
      "last_updated_date": 1767247200000,
      "curb_zone_ids": [
        "e4b7f1d2-1234-5678-9012-abcdef123456"
      ]
    }
  ]
}
```

## 2. `GET /curbs/zones`: unique curb zones within each corridor

This response shows one sample curb zone from each corridor before the pricing change. Both zones reference the same initial $2/hour parking policy because their rules and prices are identical.

```JSON
{
  "zones": [
    {
      "curb_zone_id": "003aa310-e7e2-5500-b395-c4e77c512918",
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [-79.3892, 43.6512],
            [-79.3884, 43.6512],
            [-79.3884, 43.6513],
            [-79.3892, 43.6513],
            [-79.3892, 43.6512]
          ]
        ]
      },
      "curb_policy_ids": [
        "2bdbff91-5f3c-58df-b7b6-c93419012d21"
      ],
      "published_date": 1767247200000,
      "last_updated_date": 1767247200000,
      "start_date": 1767247200000,
      "name": "MS-N-001",
      "curb_area_ids": [
        "7b03ef54-194f-4d7a-a9f1-52b945fa52d1"
      ]
    },
    {
      "curb_zone_id": "e4b7f1d2-1234-5678-9012-abcdef123456",
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [-79.3871, 43.6512],
            [-79.3863, 43.6512],
            [-79.3863, 43.6513],
            [-79.3871, 43.6513],
            [-79.3871, 43.6512]
          ]
        ]
      },
      "curb_policy_ids": [
        "2bdbff91-5f3c-58df-b7b6-c93419012d21"
      ],
      "published_date": 1767247200000,
      "last_updated_date": 1767247200000,
      "start_date": 1767247200000,
      "name": "BA-N-001",
      "curb_area_ids": [
        "6b84aa91-4ee6-482d-87ff-b1e474f3ad91"
      ]
    }
  ]
}
```

## 3. `GET /curbs/policies`: applied across both corridors

This response shows the shared $2/hour parking policy initially referenced by the sample zones in both corridors. One policy is used because the activity, rate, time limit, and operating times are the same.

```JSON
{
  "policies": [
    {
      "curb_policy_id": "2bdbff91-5f3c-58df-b7b6-c93419012d21",
      "published_date": 1767247200000,
      "priority": 1,
      "rules": [
        {
          "activity": "parking",
          "max_stay": 120,
          "max_stay_unit": "minute",
          "rate": [
            {
              "rate": 200,
              "rate_unit": "hour"
            }
          ]
        }
      ],
      "time_spans": [
        {
          "days_of_week": ["mon", "tue", "wed", "thu", "fri"],
          "time_of_day_start": "08:00",
          "time_of_day_end": "18:00"
        }
      ]
    }
  ]
}
```

## 4. `GET /metrics/aggregates`: for the past month across both corridors for comparison

This response is an aggregated snapshot of occupancy at 1 PM across several days. It includes hourly records for the sample zones and an area-level record so users can compare individual zone activity with activity across a larger corridor area and use the hourly records to calculate monthly results. Aggregates more than one hour must be calculated outside of standard CDS API queries.

```JSON
{
  "aggregates": [
    {
      "curb_place_type": "zone",
      "curb_place_id": "003aa310-e7e2-5500-b395-c4e77c512918",
      "metric_type": "occupancy_percent",
      "date": "2026-06-08",
      "hour": 13,
      "value": 88
    },
    {
      "curb_place_type": "zone",
      "curb_place_id": "003aa310-e7e2-5500-b395-c4e77c512918",
      "metric_type": "occupancy_percent",
      "date": "2026-06-15",
      "hour": 13,
      "value": 90
    },
    {
      "curb_place_type": "zone",
      "curb_place_id": "003aa310-e7e2-5500-b395-c4e77c512918",
      "metric_type": "occupancy_percent",
      "date": "2026-06-22",
      "hour": 13,
      "value": 92
    },
    {
      "curb_place_type": "zone",
      "curb_place_id": "e4b7f1d2-1234-5678-9012-abcdef123456",
      "metric_type": "occupancy_percent",
      "date": "2026-06-08",
      "hour": 13,
      "value": 48
    },
    {
      "curb_place_type": "zone",
      "curb_place_id": "e4b7f1d2-1234-5678-9012-abcdef123456",
      "metric_type": "occupancy_percent",
      "date": "2026-06-15",
      "hour": 13,
      "value": 50
    },
    {
      "curb_place_type": "zone",
      "curb_place_id": "e4b7f1d2-1234-5678-9012-abcdef123456",
      "metric_type": "occupancy_percent",
      "date": "2026-06-22",
      "hour": 13,
      "value": 52
    },
    {
      "curb_place_type": "area",
      "curb_place_id": "7b03ef54-194f-4d7a-a9f1-52b945fa52d1",
      "metric_type": "occupancy_percent",
      "date": "2026-06-22",
      "hour": 13,
      "value": 90
    },
    {
      "curb_place_type": "area",
      "curb_place_id": "6b84aa91-4ee6-482d-87ff-b1e474f3ad91",
      "metric_type": "occupancy_percent",
      "date": "2026-06-22",
      "hour": 13,
      "value": 50
    }
  ]
}
```

## 5. `GET /curbs/policies`: generate new policy with adjusted rate for Corridor B, as well as removing the current policy on those zones.

This response shows the new $3/hour policy for Corridor A starting on July 1, 2026. Corridor B continues to reference the original $2/hour policy.

```JSON
{
  "policies": [
    {
      "curb_policy_id": "65d45563-e9c8-4d0a-b6b0-735af6f22df5",
      "published_date": 1782878400000,
      "priority": 1,
      "rules": [
        {
          "activity": "parking",
          "max_stay": 120,
          "max_stay_unit": "minute",
          "rate": [
            {
              "rate": 300,
              "rate_unit": "hour"
            }
          ]
        }
      ],
      "time_spans": [
        {
          "days_of_week": ["mon", "tue", "wed", "thu", "fri"],
          "time_of_day_start": "08:00",
          "time_of_day_end": "18:00"
        }
      ]
    }
  ]
}
```

## 6. `GET /curbs/zones`: updated curb zones in Corridor A curb area. 

This output shows how the Corridor A zone changes when the new policy is applied. The new policy becomes the zone’s current policy, while the old policy moves to `prev_policies` with the dates during which it was active.

```JSON
{
  "zones": [
    {
      "curb_zone_id": "003aa310-e7e2-5500-b395-c4e77c512918",
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [-79.3892, 43.6512],
            [-79.3884, 43.6512],
            [-79.3884, 43.6513],
            [-79.3892, 43.6513],
            [-79.3892, 43.6512]
          ]
        ]
      },
      "curb_policy_ids": [
        "65d45563-e9c8-4d0a-b6b0-735af6f22df5"
      ],
      "prev_policies": [
        {
          "curb_policy_ids": [
            "2bdbff91-5f3c-58df-b7b6-c93419012d21"
          ],
          "start_date": 1767247200000,
          "end_date": 1782878400000
        }
      ],
      "published_date": 1767247200000,
      "last_updated_date": 1782878400000,
      "start_date": 1767247200000,
      "name": "MS-N-001",
      "curb_area_ids": [
        "7b03ef54-194f-4d7a-a9f1-52b945fa52d1"
      ]
    }
  ]
}
```

## 7. `GET /metrics/aggregates`: for the latest month across both corridors for comparison to see how rate changes adjusted behaviour. 

This response provides the same type of 1 PM aggregated snapshot after the Corridor A pricing change. Comparing these hourly zone and area records with the earlier output helps users evaluate how occupancy changed and calculate updated monthly results.

```JSON
{
  "aggregates": [
    {
      "curb_place_type": "zone",
      "curb_place_id": "003aa310-e7e2-5500-b395-c4e77c512918",
      "metric_type": "occupancy_percent",
      "date": "2026-07-06",
      "hour": 13,
      "value": 76
    },
    {
      "curb_place_type": "zone",
      "curb_place_id": "003aa310-e7e2-5500-b395-c4e77c512918",
      "metric_type": "occupancy_percent",
      "date": "2026-07-13",
      "hour": 13,
      "value": 78
    },
    {
      "curb_place_type": "zone",
      "curb_place_id": "003aa310-e7e2-5500-b395-c4e77c512918",
      "metric_type": "occupancy_percent",
      "date": "2026-07-20",
      "hour": 13,
      "value": 80
    },
    {
      "curb_place_type": "zone",
      "curb_place_id": "e4b7f1d2-1234-5678-9012-abcdef123456",
      "metric_type": "occupancy_percent",
      "date": "2026-07-06",
      "hour": 13,
      "value": 70
    },
    {
      "curb_place_type": "zone",
      "curb_place_id": "e4b7f1d2-1234-5678-9012-abcdef123456",
      "metric_type": "occupancy_percent",
      "date": "2026-07-13",
      "hour": 13,
      "value": 72
    },
    {
      "curb_place_type": "zone",
      "curb_place_id": "e4b7f1d2-1234-5678-9012-abcdef123456",
      "metric_type": "occupancy_percent",
      "date": "2026-07-20",
      "hour": 13,
      "value": 74
    },
    {
      "curb_place_type": "area",
      "curb_place_id": "7b03ef54-194f-4d7a-a9f1-52b945fa52d1",
      "metric_type": "occupancy_percent",
      "date": "2026-07-20",
      "hour": 13,
      "value": 78
    },
    {
      "curb_place_type": "area",
      "curb_place_id": "6b84aa91-4ee6-482d-87ff-b1e474f3ad91",
      "metric_type": "occupancy_percent",
      "date": "2026-07-20",
      "hour": 13,
      "value": 72
    }
  ]
}
```

# Monthly Occupancy Comparison

This table summarizes the occupancy results calculated from the aggregate records before and after the Corridor A policy change.

| Corridor                    | Sample Zone ID                           | Previous Policy                          | Active Policy                            | Before Policy Change | After Policy Change |
| --------------------------- | ---------------------------------------- | ---------------------------------------- | ---------------------------------------- | -------------------- | ------------------- |
| Main Street, Corridor A     | `003aa310-e7e2-5500-b395-c4e77c512918` | `2bdbff91-5f3c-58df-b7b6-c93419012d21` | `65d45563-e9c8-4d0a-b6b0-735af6f22df5` | 90%                  | 78%                 |
| Broadway Avenue, Corridor B | `e4b7f1d2-1234-5678-9012-abcdef123456` | `2bdbff91-5f3c-58df-b7b6-c93419012d21` | `2bdbff91-5f3c-58df-b7b6-c93419012d21` | 50%                  | 72%                 |

# Pricing Comparison

This table shows that only Corridor A receives a new pricing policy, while Corridor B continues using the shared original $2/hour policy.

| Corridor                    | Sample Zone ID                           | Previous Policy                          | Active Policy                            | Original Rate | Updated Rate |
| --------------------------- | ---------------------------------------- | ---------------------------------------- | ---------------------------------------- | ------------- | ------------ |
| Main Street, Corridor A     | `003aa310-e7e2-5500-b395-c4e77c512918` | `2bdbff91-5f3c-58df-b7b6-c93419012d21` | `65d45563-e9c8-4d0a-b6b0-735af6f22df5` | \$2/hour      | \$3/hour     |
| Broadway Avenue, Corridor B | `e4b7f1d2-1234-5678-9012-abcdef123456` | `2bdbff91-5f3c-58df-b7b6-c93419012d21` | `2bdbff91-5f3c-58df-b7b6-c93419012d21` | \$2/hour      | $2/hour      |

# Other Applications

CDS can support other approaches to pricing the curb correctly, including:

- **Time-of-day pricing:** Cities can use curb events and aggregates to identify peak and off-peak demand periods, then apply different curb policies by time of day. For example, a zone may have a higher rate during midday commercial activity and a lower rate in the evening.

- **Dynamic pricing:** Cities can use regularly updated occupancy or revenue aggregates to adjust prices over time. If a zone is consistently overutilized, rates can increase; if it is underutilized, rates can decrease.

- **Adding or removing paid spaces:** Cities can compare demand across curb zones and adjust how much curb space is allocated to paid parking. If occupancy is high and turnover is low, additional curb spaces may be converted to paid parking. If demand is low, spaces may be reassigned to loading, pickup/drop-off, parklets, or other uses.

- **Comparing policy outcomes:** Cities can evaluate how different curb policies affect utilization, turnover, and revenue across areas. This helps determine whether pricing changes are achieving the desired policy outcome.

- **Revenue management:** Cities can combine payment events and occupancy aggregates to understand whether pricing changes are increasing curb access, improving turnover, or generating revenue in line with policy goals.

---