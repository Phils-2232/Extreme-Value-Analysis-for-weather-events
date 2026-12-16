# Extreme Value Analysis for weather events

I got the idea for this project after watching the Veritasium video on extreme events, which shows how statistics can be used to estimate the chance of events bigger than anything recorded so far. 
This notebook applies that idea to real UK coastal data.

`Code.ipynb` fits a **Gumbel (Extreme Value Type I)** distribution to annual maxima of:

- **wind speed** from a coastal met station (2010 onwards)
- **maximum wave height (Hmax)** from a wave buoy (2014 onwards)

and uses the fits to:

1. draw Gumbel probability plots (observed annual maxima vs the reduced variate -ln(-ln P))
2. estimate the 2, 5, 10, 20 and 50-year return levels for wind speed and wave height
3. estimate the probability that both the wind and the wave records are beaten in the same year, assuming the two are independent

## Method

- For each year, take the maximum reading. Readings above physically plausible limits (wind ≥ 50 m/s, Hmax ≥ 15 m) are treated as sensor errors and removed first; `9999` is the missing-value code in the raw files.
- Sort the n annual maxima from smallest to largest and give the i-th one the non-exceedance probability P = i / (n + 1) (Weibull plotting position).
- Return period: T = 1 / (1 − P).
- Fit a straight line of annual maximum against -ln(-ln P) by least squares. The intercept and slope are the Gumbel location and scale.

## Data

Both data files are free to download from the **National Network of Regional Coastal Monitoring Programmes / Channel Coastal Observatory**: https://coastalmonitoring.org/realtimedata/

1. Open the Realtime Data map and choose the met station (wind data) and the wave buoy (wave data).
2. Download the full record for each one (all years) as text files.
3. Save them in a `data/` folder next to the notebook with these names:

```
data/WgP_met_all_years.txt     # met station: Date, Time, Wind (m/s), Wind Dir, Gust, Baro, Tair, Rainfall, Solar, UV, RH, flag
data/SMS_wave_all_years.txt    # wave buoy:   Date, Time, Latitude, Longitude, Flag, Hs, Hmax, Tp, Tz, Dirp, Spread, SST
```

The data are supplied under the Open Government Licence. Please credit: *Data courtesy of the Channel Coastal Observatory / National Network of Regional Coastal Monitoring Programmes.*

## How to run

```bash
git clone https://github.com/Phils-2232/Extreme-Value-Analysis-for-weather-events.git
cd Extreme-Value-Analysis-for-weather-events
pip install -r requirements.txt
# put the two data files in data/ (see above)
jupyter notebook Code.ipynb
```

All paths are relative, so the notebook runs the same way on any machine.

## Limitations

- With only about 10–16 years of annual maxima, return levels beyond about 20 years are rough extrapolations.
- The first and last years in each record may be incomplete, which can bias their maxima downwards.
- Wind and waves are both driven by storms, so they are unlikely to be independent. The joint probability is therefore probably an underestimate.
- A least-squares fit on the probability plot is simple and easy to see. Maximum-likelihood fitting (e.g. `scipy.stats.gumbel_r.fit`) or a full GEV fit would be more rigorous.
