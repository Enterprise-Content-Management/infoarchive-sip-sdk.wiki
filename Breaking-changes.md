# 6.0.0

- Renamed packages from `com.emc` to `com.opentext`
- Removed `@deprecated` methods in `HttpClient` and `RestClient`
- Removed deprecated property `ia.applicaton.name`; use `ia.application.name` instead
- Removed `ClientConfigurationFinder`; properties must now be explicitly provided
- Removed `InfoArchiveConfigurers` and changed `ArchiveClients` to generalize the way the server is configured
- Renamed `SearchDataBuilder.equal` to `isEqual` and `notEqual` to `isNotEqual`
- Renamed some DTO classes to make them proper plural names and align with InfoArchive terminology
