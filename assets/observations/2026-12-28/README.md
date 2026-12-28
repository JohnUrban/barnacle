# 2026-12-28 — Rain and coastal surge: morning flood (e01)

Verbatim reports: [flood-measurements.txt](flood-measurements.txt).
Episode home: [e01/](e01/README.md). Ledger rows:
`data/labeled_observations.csv`, 2026-12-28, observer john.

| | |
|---|---|
| Bay (Sandy Hook, preliminary, pulled 09:24 EST) | 5.537 ft MLLW at 08:30; 6.509 at 09:18, rising; at SW-grate level (6.34) about 09:06; observed surge +2.05 to +2.38 ft from 07:42 to 09:18 |
| Astronomical high | 5.099 ft MLLW at 11:06 EST |
| Barnacle's call for the 11:05 tide | per-tide table and alerts: SEVERE, 8.3 ft MLLW (NWS coastal flood product). Water curve at 09:23: about +13 in over the SW grate (about 7.4 ft MLLW) |
| Radar nowcast | 08:23 run: street +0.0 in vs the SW grate, projected +6.3; 08:45 run: +4.4, projected +5.7 |
| Owner, about 08:30 | "It was on the street and up to the curb" on his side of Bay Ave, not on the far side near the VFW and parking lot |
| Owner, on asking | "The water was about level with the curb perhaps." Band 3.78–4.16 ft NAVD88, his side only |
| Owner, about 09:30 | "on both sides of the street, and was crossing central at the VFW^parkinglot side"; band at or above 3.91 ft NAVD88. Bay 6.643 ft MLLW at 09:24 (+3.6 in over the SW grate) |
| Owner, 09:35 | "over the curb, especially at the upstream grate where it is over by an inch or so ... not quite to the bottom of the lawn step"; band 4.16–4.33 ft NAVD88. Bay 6.688 ft MLLW at 09:30 (3.87 ft NAVD88); nowcast 09:24 street +8.8 in (4.25 ft) |

## Bad gauge readings, 08:24 and 08:30 EST

Sandy Hook returned no new readings from 07:48 to 08:24. It then served
7.719 ft at 08:24 and 8.263 ft at 08:30 (as published in forecast.json at
commits 1119db360 and d6d4db279). NOAA's series pulled at 09:24 has 5.435
and 5.537 ft for those times.

- Nowcast 08:29 (6f1e9335c): bay 4.899 ft NAVD88 marked "observed",
  street +17.4 in, SEVERE. Still the stored day max at 09:21. Rejected in
  `data/nowcast_daymax_rejections.json` at 09:40 (owner approved 09:33).
- Hourly 08:38 (d6d4db279): surge +4.928 ft marked "ok"; water curve peak
  +41.7 in over the SW grate. Replaced by the 08:46 run (0a2a472d6).
- Alert state shows sends stamped 13:31:17Z and 13:38:46Z (email and ntfy);
  the first also carries the ntfy imminent stamp.

The owner's five screenshots of the widget and pages (08:51–08:53 EST) are
in [surfaces/](surfaces/README.md).

Status at 09:40: in progress; later reports are appended.
