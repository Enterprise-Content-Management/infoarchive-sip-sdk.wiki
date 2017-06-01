# 6.0.0

- Removed `@deprecated` methods
- Renamed packages from `com.emc` to `com.opentext`
- Reorganized packages to better express offered functionality
- Renamed some classes/methods to make their intent clearer or to align with a naming scheme
- Removed `InfoArchiveConfigurers` and changed `ArchiveClients` to generalize the way the server is configured
- Removed `ClientConfigurationFinder`; properties must now be explicitly provided
- Removed unused class `SearchOptions`
- Removed misspelled property `ia.applicaton.name`; use `ia.application.name` instead
