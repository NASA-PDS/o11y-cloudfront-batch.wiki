PDS (Planetary Data Systems) Web Analytics Dashboards are a set of data analytics dashboards that report on web traffic for the various PDS nodes:

- Atmospheres (ATM)
- Cartography and Imaging (IMG)
- Geosciences (GEO)
- Navigational and Ancillary Information Facility (NAIF)
- Planetary Plasma Interactions (PPI)
- Ring-Moon Systems (RMS)
- Small Bodies (SBN)

The dashboards have been created primarily with AWS using Athena as a serverless NoSQL backend, and QuickSight as the data visualization and dashboarding platform. This repository contains code, SQL queries, and other scripts that facilitate the creation of the data pipelines and dashboards. 