# Landline parcels

Pre-built Florida lot lines for the [Landline](https://landline-map.vercel.app) map.

`florida.pmtiles` (in Releases) holds parcel outlines for all 67 Florida counties
(about 10.8 million lots), zoom 12-15, as a PMTiles vector tile archive. Layer `parcels`,
properties: `id`, `parcelnumb`, `county`, `use`, `headline`.

Source: Florida Department of Revenue statewide cadastral parcels (county property
appraisers), via the FDACS GIO parcel service. Public records.

The archive is split into 95 MB parts in `parts/` (GitHub's file size limit). Joined in
order (`cat parts/florida.pmtiles.* > florida.pmtiles`) they make the archive;
the Landline server reads byte ranges across the parts directly.
