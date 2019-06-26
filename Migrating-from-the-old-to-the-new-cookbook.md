The cookbook in `analysis3-19.04` is not compatible with previous versions. This page lists some of the changes needed to migrate old notebooks to the new cookbook.

- Replace `cc.get_nc_variable` with `cc.querying.getvar` and remove the .nc filename argument (or put it after the session as an `ncfile` argument)