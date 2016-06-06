## Branches
There are 3 main work branches:

1. `qgis_server` : Branch for developing QGIS Server backend for GeoNode. No `geosafe`'s code here.
2. `geosafe`: Branch for developing GeoSAFE app as a GeoNode plugin. This also contains some qgis_server's code, since there are some functionalities that will only work with QGIS Server backend (e.g. qml style)
3. `develop` : Aggregate work between `qgis_server` and `geosafe` branch.

## Workflow
Working on `qgis_server` features / code:

1. Code in your on fork / branch.
2. After you finished, make a PR to `qgis_server` branch in `kartoza` repository.
3. After making sure there is no conflict, merge the PR to `qgis_server` branch.
4. Create a local new branch (e.g. `temp_develop` or `develop`) which check out from `kartoza/develop`
5. Merge `kartoza/qgis_server` to this branch.
6. Create a PR to `kartoza/develop` branch from this branch.
7. After making sure there is no conflict, merge the PR to `develop` branch.
8. Update the server, using `git fetch origin` and `git checkout origin/develop`. *origin is alias for kartoza remote repository.


Working on `geosafe` features / code:

1. Code in your on fork / branch.
2. After you finished, make a PR to `geosafe` branch in `kartoza` repository.
3. After making sure there is no conflict, merge the PR to `geosafe ` branch.
4. Create a local new branch (e.g. `temp_develop` or `develop`) which check out from `kartoza/develop`
5. Merge `kartoza/geosafe` to this branch.
6. Create a PR to `kartoza/develop` branch from this branch.
7. After making sure there is no conflict, merge the PR to `develop` branch.
8. Update the server, using `git fetch origin` and `git checkout origin/develop`. *origin is alias for kartoza remote repository.
9. If you need some `qgis_server` functionality, please take it from `kartoza/develop`.


## Notes
1. Staging should check out from kartoza/develop only
2. If you need to test in staging, please revert it back after you finished