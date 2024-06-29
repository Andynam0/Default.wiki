#repo=* //haversine(36.12, -86.67, 33.94, -118.40) ==> 2887.259950607112
| origin_lat := 36.12 // Nashville Airport //https://rosettacode.org/wiki/Haversine_formula#  2888 +/- 10  (1794.52 MILES)
| origin_lon := -86.67 
| dest_lat := 33.94
| dest_lon := -118.40 
| r := 3959 /* Earth radius in miles */ | rk := 6372.8 /* Earth radius in kilometers */
| lat_1 := math:deg2rad(origin_lat) | lon_1 := math:deg2rad(origin_lon) | lat_2 := math:deg2rad(dest_lat) | lon_2 := math:deg2rad(dest_lon)
| diff_lat := (lat_2 - lat_1) | diff_lon := (lon_2 - lon_1)
| dlat_2 := (diff_lat /2) | dlon_2 := (diff_lon /2)
| a := ((math:sin("dlat_2") * math:sin("dlat_2")) + (math:sin("dlon_2") * math:sin("dlon_2")) * math:cos("lat_1") * math:cos("lat_2"))
| a_sqrt := math:sqrt("a")
| c := 2 * math:arcsin("a_sqrt")
| miles := r * c
| km := rk * c
| groupBy([miles,km,origin_lon,origin_lat,dest_lon,dest_lat,r,rk,lat_1,lat_2,lon_1,lon_2,diff_lat,diff_lon,dlat_2,dlon_2,a,a_sqrt,c])