Wildfire case dataset (Source: ICS-209 sitreps, ics209_sitreps_deleted_hist2_2001to2013.csv)

CaseA_Idaho_Jul-Aug2001   54 fire sites, ignition period 2001-07-12 ~ 08-20, Idaho and surrounding states, pairwise distances 4.0 ~ 844.6 km
CaseB_California_Aug2001  29 fire sites, ignition period 2001-07-24 ~ 09-01, California, pairwise distances 5.5 ~ 543.1 km

*_fires.csv        Fire site information (idx matches the row/column indices of the distance matrix)
  lat, lon             Fire site latitude and longitude (decimal degrees; west longitude is negative)
  start / start_day    Ignition time / days elapsed relative to the earliest ignition in the case
  acres_final          Smoothed final burned area (acres)
  growth_days          Growth period (days from ignition until the area reaches 99% of the final burned area; minimum of 1 day)
  fsr_mean_acres_day   = acres_final / growth_days (acres/day)
  fsr_mean_ha_day      Same rate in hectares per day
  fsr_peak_acres_day   Peak daily spread rate (acres/day)
  radius_km            Radius of the equivalent circle (converted from area), used as the mean spread rate $\delta$
  radial_km_day        Average expansion speed of the equivalent radius = radius_km / growth_days (km/day)