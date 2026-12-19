# Departures change walks

For each of 1,759 railway stations in Great Britain, this is the longest walk between two platforms that trains use there, in minutes. The Departures app adds its own margin to this walk to decide how long to allow for a change of trains at that station.

The walks come from [StationWalk](https://github.com/nunnethan/StationWalk), which works them out from OpenStreetMap. This repository is published because the change times use OpenStreetMap data, and the Open Database Licence asks for that data to be shared on the same terms.

## The file

`change-walks.csv` has one row per station:

| Column | What it is |
|---|---|
| `crs` | the station’s three-letter code |
| `walk_minutes` | the longest StationWalk walk, in whole minutes, between two platforms that trains have used at the station |

A station isn’t listed when OpenStreetMap doesn’t number its platforms, or doesn’t join the ones trains use.

## How it’s made

1. Take a published StationWalk database. `provenance.json` names the release and its SHA-256.
2. For each station, list the platforms that trains have used there in the four weeks before the file was made.
3. Look up StationWalk’s walk between every pair of those platforms, and keep the longest.

The list of platforms comes from the live running of trains and isn’t published here. Only the walk minutes are. Each version of the file is a [release](../../releases), tagged by the date it was made. The Departures app only uses a file after it has been published here, byte for byte.

## Please read before relying on it

These are estimates from community mapping, for an unhurried adult with no luggage on an empty station. OpenStreetMap may be incomplete or out of date at any station. They say nothing about lifts, closures or how busy a station is. They aren’t a recommendation of how long anyone needs to change trains.

This repository isn’t associated with, or endorsed by, National Rail, Network Rail, any train company, or the OpenStreetMap Foundation.

## Licence

`change-walks.csv` contains information from [OpenStreetMap](https://www.openstreetmap.org/copyright), © OpenStreetMap contributors, and is made available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The full text is in [LICENSE-ODbL.txt](LICENSE-ODbL.txt). Any rights in the individual contents are licensed under the [Database Contents License 1.0](https://opendatacommons.org/licenses/dbcl/1-0/).

If you show these walks to other people, credit OpenStreetMap as its [attribution guidelines](https://osmfoundation.org/wiki/Licence/Attribution_Guidelines) describe. If you publicly use a changed version, the ODbL asks you to share it on the same terms.

The file is offered as it is, with no warranty, in line with section 7 of the ODbL.
