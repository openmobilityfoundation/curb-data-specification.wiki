The [Curb Data Specification](https://github.com/openmobilityfoundation/curb-data-specification) (CDS) is being used in city and company pilot projects to solve curb demand problems and other use cases.  The Curbs API contains endpoints published by cities that define curb zones, spaces, areas, and polices. It works together with the other CDS APIs, Events and Metrics, to provide dynamic curb management for public and private entities. 

In this document the [Working Group Steering Committee](https://github.com/openmobilityfoundation/curb-data-specification/wiki#steering-committee) outlines a few real-world use cases, and how to use the CDS Curbs endpoints to make them happen.

## Package Delivery
A commercial curb user wants to know the closest curb zone to delivery packages to a downtown commercial high rise.

**CDS Curbs Usage:**

Send the building's latitude and longitude and acceptable distance into the /zones endpoint to get a list of nearby curb zones. Grab the ID of the zone you want to use and pass that into the /policies endpoint to discover the detailed regulations at that curb zone. Use the optional /spaces endpoint to see what specific parking spaces may be usable by your fleet.

## Share Curb Zones Publicly
A city would like to publish their commercial curb zones publicly for any potential curb users to understand curb locations and regulations.

**CDS Curbs Usage:**

Transform a relevant subset of your digital or non-digital curb information into the CDS format. Create a server that serves this information through Curbs endpoints to the internet: /zones, /policies, /area (optional), /spaces (optional). Write a software application that allows people to query each endpoint with the required CDS parameters.

## ...
...

**CDS Curbs Usage:**

...