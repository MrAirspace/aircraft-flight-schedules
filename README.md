# Aircraft Flight Schedules
Datasets featuring global, **high-level** flight schedules extracted from worldwide aircraft ADS-B position transmissions.

Published per quarter of a year, starting from 2024+ onwards. Covers all flights globally as long as within coverage of the [ADSBlol](https://github.com/adsblol) initiative.

<img width="1692" height="1922" alt="from raw adsb to flights to extracted flight schedules - example for egkk airport" src="https://github.com/user-attachments/assets/7700a3ac-1f12-4df8-96c8-1d7c4d6e3f29" />


# Data Sources
1) This project uses ADS-B data from the [ADSBlol](https://github.com/adsblol) initiative. Consider supporting their great project.
2) This project uses route vs. callsign data from [vradarserver/Andrew Whewell](https://github.com/vradarserver/standing-data/tree/main/routes/schema-01), to offer a crosscheck of (ADS-B position derived) routes with additional route data provided by aforementioned source. Again, consider supporting this great initiative.
3) Apart from the *standard* aircraft type data provided by ADSBlol, this project uses *detailed* aircraft type descriptions (for *airline* aircraft only), added by application of the [adsbdb.com](https://www.adsbdb.com/) public API. As with all of aforementioned sources, please consider supporting this great initiative.


# Data Processing
Each day, ADSBlol publishes ADS-B data in two versions: prod-0 and staging-0. The largest file (by file size) is selected for each day.

After extracting the data, ADS-B transmissions are retained for all aircraft, but only about 1 in every 4 messages per aircraft is kept - more specifically the detailed ones, not the basic intermediate transmissions. This primarily affects the accuracy of the enroute phase which for extraction of arrival and departure data of a flight is of less relevance anyway. At the same time, this ensures that processing the cumulative data for each quarter of a year remains feasible:
![full transmission only](https://github.com/user-attachments/assets/b029b3a1-c431-4c2a-8b52-21170b2b1d30)


# Where to Get the Extracted Flight Datasets?
See the [Releases](https://github.com/MrAirspace/aircraft-flight-logs/releases) section of this repository for a parquet file with the flights per aircraft, per quarter of a year.


# How to Load the Extracted Flight Dataset?
The parquet filetype has been selected to keep flights data manageable in terms of size and processing/loading times. Each quarter features approx. 10-15+ million flights and ~500,000 aircraft, which in csv format would total approx. 3+ GB. Hence the selection of a parquet filetype, which stays below 1 GB.
Loading a parquet file is very straightforward with python:

`df = pandas.read_parquet('2024_Q1.parquet')`

Furthermore, to check the parquet dataset without python, you can use tools like [ParquetViewer](https://github.com/mukunku/ParquetViewer) which feature a user interface/GUI and can be installed on Windows as exe.


# The Flight Schedules - Which Column is What?
Below an explanation of which column features which data:

<img width="1751" height="344" alt="gen + departure data2" src="https://github.com/user-attachments/assets/c97a9034-34ad-4b5c-b667-08d0a5e1dada" />

- 'ICAO_Hex' = the unique 24-bit hexadecimal address assigned to the aircraft transponder

- 'Reg' = the registration (tail number) of the aircraft

- 'AC_Type' = the ICAO aircraft type code

- AC_Type_Description' = the full aircraft type designator inlcuding manufacturer

- AC_Type_Detailed' (_NEW as of 2026 Q1!_) = further aircraft type details (for commercial aircraft only), allows to differentiate pax, cargo and VIP aircraft types if the basic ICAO type code is the same (example: 'A332' possible in both cargo and pax variants, this column then further clarifies 'A330 243F' or 'A330 203')

- 'Airline' = the airline ICAO code, as derived from the callsign

- 'Callsign' = the callsign of the flight, basically speaking a flight number for ATC purposes

- 'Track_Origin_Lat' = starting point of the track of a flight - WGS84 latitude in decimal format. Whenever possible, this is filtered for a position on the airport's runway, but for areas with limited/no coverage, this can also be a point in flight (further details in sections below)

- 'Track_Origin_Lon' = starting point of the track of a flight - WGS84 longitude in decimal format. Whenever possible, this is filtered for a position on the airport's runway, but for areas with limited/no coverage, this can also be a point in flight (further details in sections below)

- 'Track_Origin_FL_Ft' = starting flight level of the track of a flight. Whenever possible, this is the last 'ground' entry on the runway, but for areas with limited/no coverage, this can also be an in-flight flight level (further details in sections below)

- 'Track_Origin_DateTime_UTC' = starting date and time of the track of a flight - YYYY-MM-DD HH:MM:SS UTC format. Whenever possible, this is the runway time, but for areas with limited/no coverage, this can also be an in-flight date/time (further details in sections below)

- 'Track_Origin_ApplicableAirports' = airport(s) in the vicinity of the starting point of the track of a flight - airport ICAO code (further details and possible cases in sections below)


<img width="1742" height="375" alt="gen + arrival data2" src="https://github.com/user-attachments/assets/a6664624-d6c8-43ca-b259-63db60c6eb56" />

- 'Track_Destination_Lat' = endpoint of the track of a flight - WGS84 latitude in decimal format. Whenever possible, this is filtered for a position on the airport's runway, but for areas with limited/no coverage, this can also be a point in flight (further details in sections below)

- 'Track_Destination_Lon' = endpoint of the track of a flight - WGS84 longitude in decimal format. Whenever possible, this is filtered for a position on the airport's runway, but for areas with limited/no coverage, this can also be a point in flight (further details in sections below)

- 'Track_Destination_FL_Ft' = end flight level of the track of a flight. Whenever possible, this is the first 'ground' entry on the runway, but for areas with limited/no coverage, this can also be an in-flight flight level (further details in sections below)

- 'Track_Destination_DateTime_UTC' = end date and time of the track of a flight - YYYY-MM-DD HH:MM:SS UTC format. Whenever possible, this is the runway time, but for areas with limited/no coverage, this can also be an in-flight date/time (further details in sections below)

- 'Track_Destination_ApplicableAirports' = airport(s) in the vicinity of the endpoint of the track of a flight - airport ICAO code (further details and possible cases in sections below)

- 'Route_Validation_Based_on_Callsign' = to correct flights of which the ADS-B track was incomplete (see details in sections below), a callsign vs route lookup ensures a start/end airport are nevertheless available - for reference in addition to the raw data

_Note: sometimes the ADS-B antenna coverage is limited to the extent that the entire arrival or departure part of a flight was unavailable. In that case, those arr or dep cells feature a " - " only._


# Data Timeframes
The data is published per quarter of a year. The 4 quarters of each year feature some overlap to ensure flights are complete (not cut in half at the quarter boundaries). Thereby, when combining the quarterly files to a yearly schedule, there will be some overlap in flights.

Do not use 'df.drop_duplicates()', but instead identify overlap flights by checking whether the entry in the df column 'Track_Origin_DateTime_UTC' falls within the quarter months of the pertaining parquet file:

```
df['Month_UTC'] = pandas.to_datetime(df['Track_Origin_DateTime_UTC'], errors = 'coerce').dt.month

if str(file).endswith('Q1.parquet'):
    df['Inside_Season'] = df['Month_UTC'].isin([1, 2, 3])
elif ... (for the other quarters)
```


# Data Coverage
_Status Q2 2024_
![image](https://github.com/user-attachments/assets/b96a126c-00aa-4076-9882-f5a84669eb13)
Aircraft coverage of ADSBlol initiative. Time of day ~13:00 UTC to have reasonable ops in all continents - no midnight situation in major markets (image above)


_Update Q4 2026_

Recorded position transmissions for a day in December 2026. Clearly apparent the increased coverage in Asia, South-America and the Middle-East:

<img width="1190" height="662" alt="status2026-12" src="https://github.com/user-attachments/assets/20c4bb19-d4cb-47b6-9042-d8eb6e8089a4" />


# Data Enrichment - Against Limited Coverage in Certain Areas (1) & GPS Spoofing (2)
Given potentially limited ADS-B reception coverage of the ADSBlol initiative in certain continents (1) or GPS spoofing (2), some aircraft tracks start after the airport of origin or end before the airport of destination. For those cases, further (validation) route data has been added to the flights by looking up the aircraft flight callsign and matching it with the open-source aircraft callsign vs route dataset of [vradarserver/Andrew Whewell](https://github.com/vradarserver/standing-data/tree/main/routes/schema-01).


# License
Please use in line with the license defined in this repository. No guarantee, no liability, no warranty, open-source datasets. More precisely, respective ODbL license concerns the datasets available under the releases section, *not* this readme text/images.


# Contact
For questions, please refer to my LinkedIn profile [Sebastiaan Menger - LinkedIn](https://de.linkedin.com/in/sebastiaanmenger)


# Upon Request
Contact me for enhanced datasets featuring:
- Filtered airport-specific cleaned flight schedules
- Aircraft seats
- Probable RWY used
- Corrected RWY times in case of incomplete start/end tracks
- RWY times in local timezone/daylight saving time
- Plausible airport in case of incomplete tracks
- Ancillary data such as airline type (FSC, LCC, etc), alliance, etc
- Airport analyses such as yearly traffic patterns (e.g. seasonality) and calculation of rolling hour traffic/pax/seats figures - Examples below:

<img width="1896" height="932" alt="EHAM yr 2025" src="https://github.com/user-attachments/assets/9d3eec8b-37f2-438e-9ab6-153c285b3e37" />
<img width="1896" height="932" alt="ATM roll MAY" src="https://github.com/user-attachments/assets/a1b76828-6df1-4391-94b8-e1e35dffa760" />


# This Repository
After learning about the adsb.lol globe history initiative at the end of 2023/beginning of 2024, I have been working on deriving/extracting flights from its data, publishing the schedules here since the end of lastmentioned year (see releases).

Back then, the goal was to create the *first open-source global flight schedule dataset*, and serve as an alternative to closed-source such as OAG schedules. What started as an experiment has since evolved into an ongoing project and I hope it can also be useful for more people.


# The Flight Identification Algorithm
I am aware of 'ready to use' algorithms for the purpose of identifying flights from position transmissions, such as (but not limited to) MovingPandas. However, with so many different gap possibilities in ADS-B tracks, these did not deliver the result I was looking for. Hence in 2024 developed the algorithm inhouse using expertise from working at aviation consultancies.


# Details - What are the Date/Times in the Datasets?
This concerns high-level/approximated RWY times in UTC, so lift-off time for departures and touchdown time for arrivals. This is generally reference to the first 'ground' entry for arrivals, and the last 'ground' entry for departures. However, there can also be cases with more limited ADS-B coverage, where the track does not start or stop at the airport:

![image](https://github.com/user-attachments/assets/6c5e04a3-3268-4d6f-91cc-9f1ab479028b)

For those cases, the beginning/end of the track has been selected as the time of the flight. For further implications, see section below.


# Details - GPS Spoofing
Given ADS-B transmissions simply sending location data, wrong location data as a result of GPS spoofing can also be transmitted. This particularly affects areas in proximity of military conflicts. An example of GPS spoofed location data is featured in the image below (2024):

![gps_spoofing](https://github.com/user-attachments/assets/bf12a800-5b33-4848-afa5-6aa6d00df0f5)

In this case, the aircraft transmitted a location for its landing which is clearly spoofed. Since the algorithm to assign the airport where it landed can not find a suitable airport, it assigns the closest one (OLBA - Beirut). In order to nevertheless determine the actual airport where it landed (LLBG - Tel Aviv), the added column with callsign vs route lookup allows to understand the actual airport even in case of GPS spoofed incorrect position data.


# Details - Why are There Multiple Airports Listed for a Flight? - Option 1
Similar to the section above, for those cases where the track does not start or stop at the airport, multiple airports in the vicinity of the first/last position of the ADS-B track have been listed as options.
To nevertheless determine the plausible airport of origin/destination, validation data from [vradarserver/Andrew Whewell](https://github.com/vradarserver/standing-data/tree/main/routes/schema-01) has been included to match the aircraft flight callsign with external route data.


# Details - Why are There Multiple Airports Listed for a Flight? - Option 2
Even in case a flight features a start or end 'ground' entry, occasionally still 2 airports can be listed as options. The reason for this is that the algorithms need to find an airport for a flight start/end, and in some cases the airport reference point vs. one of its RWYs can be quite far apart (see EHAM example). To always be able to assign an airport, the algorithm searches within a 9km range. However for some airports such as KSEA, this can then add KRNT as 2nd airport option for a flight:

<img width="2458" height="1003" alt="Capture area reasons vs potential issues v2" src="https://github.com/user-attachments/assets/3c7fea67-f1ac-4c06-b7ee-f40e158826ee" />


The alternative to always search the closest airport for a flight would introduce other cases where that on its turn would not be the ideal approach either, hence the chosen way is (for these occasional cases) to deliver 2 options even though the entry is 'ground' - in those seldom cases a small check can be performed on the provided coordinates to assign to the correct airport.


# Details - Linking Transmissions into Flights vs. Considerable Timegaps
Generally speaking, the developed algorithms linking ADS-B position transmissions into flights also handle coverage gaps, such as an example below:
<img width="2000" height="849" alt="Link start + end in case of coverage gaps" src="https://github.com/user-attachments/assets/d9fc77d3-9e5a-42e3-ac0b-395d9c53cb20" />


Occasionally though, in case of flight tracks with very large timegaps (1), potential strong GPS spoofing (2) or considerable detours due to (e.g.) thunderstorms (3), the flight linking algorithm could introduce a limited amount of duplicate filghts (incorrect splitting). An example is again the Frankfurt (FRA) to Dubai (DXB) route, where the ADS-B position transmissions feature large timegaps (hours), as well as GPS spoofing over the Sea of Azov. This could sometimes make it difficult to determine what parts of the route belong together, or potentially a landing occurred in between (potentially even in an area without coverage):

<img width="2000" height="849" alt="gps spoofing vs timegap uncertainty - one flight or intermediate stop" src="https://github.com/user-attachments/assets/67737013-eaaf-41f9-b368-c3f8f43116bc" />

In the 2024 datasets, on the mentioned route, this could worst case result in approx. 10% duplicate flights being created. For the 2025-Q2 datasets and onwards, the algorithm has been tweaked to also check callsign matches of the ADS-B transmissions during the enroute phase, to reduce duplicates. On the aforementioned route example DXB - FRA, this then resulted in 95+% accurate flights.


# Details - Accuracy for General Aviation Flights
The algorithm to extract a flight route from ADS-B positon reports is primarily focussed on commercial flights. The applied airport lookup list (to assign an airport to the start/end of a flight) is focussed on airports for commercial operations. As a result, several regional small airfields for general aviation (GA) are not included. This implies that the accuracy of the assigned airport of origin/airport of destination can be lower for GA flights. In the example below, a flight actually departing from EDKS (which is not in the airport lookup list), would then be assigned 'EDLW' as the closest airport featured in the lookup list:

![Picture2](https://github.com/user-attachments/assets/e0dc6439-59f0-417b-a902-62125390e89d)

This only concerns some GA flights, which is not the main aim of the dataset given its focus on commercial flights. From 2025 onwards, for each flight the origin lat/lon as well as destination lat/lon has been included, so that manual assignment of a regional GA airfield becomes possible.

![image](https://github.com/user-attachments/assets/fb43b350-3193-4b35-ace4-6cb571e66c12)


# Details - How are Go-Arounds Considered?
In case of go-arounds/touch-and-go/baulked landings, only the final touchdown is counted as touchdown time of the flight - again with commercial flights in mind.

![image](https://github.com/user-attachments/assets/96de9c02-a204-4d1e-8198-3cb0069e93e2)


# Details - Finetuning Filtered Flights
Each quarterly file contains the flights grouped per aircraft (registration/icao hex code), including airline and airport data.

You can hence filter for various types of analyses:
- Flights per *AIRCRAFT*
    - Columns: 'ICAO_Hex' or 'Reg'

- Flights per *AIRLINE*
    - Columns: 'Airline'

- Flights per *AIRPORT*
    - Columns: 'Track_Origin_ApplicableAirports', 'Track_Destination_ApplicableAirports', 'Route_Validation_Based_on_Callsign'


When filtering flights for an airport, given (various) antenna coverage cases explained in the preceding paragraphs, some recommendations are in place:
- After filtering for the airport's ICAO code (in aforementioned columns):

- For airports with sufficient antenna coverage, check the track start/end flight level (FL) for finetuning using an appropriately low FL (ft) value:
    - Columns: 'Track_Destination_FL_Ft' or 'Track_Origin_FL_Ft' (--> depending on arr/dep!)

- Furthermore, check the track start/end lat/lon to calculate the distance towards the selected airport for finetuning using an appropriately low distance value:
    - This can also be used to finetune in case of airports in close vicinity of each other (the case elaborated in a previous paragraph reg. Seattle Tacoma Airport (KSEA) vs. Renton Municipal Airport (KRNT), or e.g. Frankfurt am Main (EDDF) vs. Frankfurt Egelsbach (EDFE) to filter out some GA movements where tracks stopped in between both airports)
    - Columns: 'Track_Destination_Lat', 'Track_Destination_Lon', 'Track_Origin_Lat', 'Track_Origin_Lon'

- For airports with limited antenna coverage, it will be required to use higher FL and distance values, at the tradeoff of reduced accuracy

- Finally, consider filtering out duplicate flights at the 'borders' of the yearly quarters (as explained in paragraphs above), and also potential duplicates as a result of incomplete ADS-B tracks (as explained in further paragraphs above). In the latter case, you can identify this by sorting flights per registration and checking it has a double arrival or departure flight when looking into the aircraft its movements at your selected airport, in chronological order.

<img width="3850" height="984" alt="example airport no flights altitude filtering vs with filtering" src="https://github.com/user-attachments/assets/390cd5ed-a39b-4211-9321-b6d2f6c1b033" />
Example airport without aforementioned filters (left) and with applied filters (right) - for commercial movements the difference is often lower, but for general aviation, the correction through filtering can be more pronounced.


# The Future
The more ADS-B receivers are added to the [adsb.lol initiative](https://github.com/adsblol/feed) through [ADSB.im software](https://adsb.im/home), the more accurate the derived flight schedules in this repository also become (accuracy of airport of origin/destination and pertaining RWY times). Please consider adding a receiver to the respective website using the links directly above.
