# Use this code in the Gee Code editor to compile. - Needs grids.

# Did this in java script

# This loads the GRID.
var grid = ee.FeatureCollection('users/YOUR_USERNAME/YOUR_GRID_ASSET');

# This loads the DATASET

var ntl = ee.ImageCollection('NOAA/VIIRS/DNB/ANNUAL_V2')
  .filterDate('2023-01-01', '2024-01-01')
  .select(['avg_rad']);

# Then reducing regions to each grid

var gridStats = ntl.map(function(img) {
  var dateStr = img.date().format('YYYY-MM-dd');
  
    return img.reduceRegions({
        collection: grid1km,
        reducer: ee.Reducer.mean(),
        scale: 463.83 // Samples native ~500m pixels inside each 1km cell
    }).map(function(feat) {
        return ee.Feature(null, feat.toDictionary()).set('date', dateStr);
    });
}).flatten();

Export.table.toDrive({
  collection: gridStats,
  description: 'grid_ntl_timeseries',
  fileFormat: 'CSV'
});

# This script can be used for any dataset within GEE. It is worth paying particular attention to the resolutions and purpose of the research. Different bands will be contained by different datasets.

# The other sets I used were: 
# ee.ImageCollection("JRC/GHSL/P2023A/GHS_BUILT_S")
# ee.ImageCollection("GOOGLE/DYNAMICWORLD/V1")
# ee.Image("UMD/hansen/global_forest_change_2025_v1_13")

# As per the criticisms of Gibson (2025), taking particular care in understanding what each dataset does and how it is calculated vastly improves their viability as tools for economic analysis. This is often lost with economic research.