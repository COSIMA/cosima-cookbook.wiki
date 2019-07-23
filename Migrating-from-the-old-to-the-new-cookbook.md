The cookbook in `analysis3-19.04` and later is not compatible with previous versions. This page lists some of the changes needed to migrate old notebooks to the new cookbook.

- Add `session = cc.database.create_session()` somewhere near the beginning of the notebook (before any other `cc.*` commands)
- Replace `cc.get_nc_variable` with `cc.querying.getvar`, add `session` as the third argument, insert `ncfile=` before the .nc filename argument (or remove the .nc filename argument, though this could potentially cause problems), and also remove any `op`, `use_bag` or `use_cache` arguments