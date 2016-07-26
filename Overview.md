
There are a few potential ways we can dice the data:

1. Focus on the spatial component; look at spatial differences or extremes. This would let us differentiate between different locations and look at non-stationarities, potentially looking at contributions from elevation and latitude. However, this would ignore temporal trends - we'd assume the GEV parameters are constant in time. 

2. Divide the dataset in half through time, looking at the first and second halves independently. We could apply the same analysis to each half, and look at differences, still with yearly blocks.

3. Break down, for each station, the timeseries into a few decades, and compute GEVs for yearly-blocked maxima; each GEV parameter set would have noise. We could then use a spatial model to evaluate the noise in the parameter sets.

4. Seasonal analyses - look at summer and winter separately.