# Breaking changes in 6.0.0

- Renamed packages from com.emc to com.opentext
- Removed `@deprecated` methods in `HttpClient` and `RestClient`
- Removed deprecated property `ia.applicaton.name`; use `ia.application.name` instead
- Removed `ClientConfigurationFinder`; properties must now be explicitly provided
- Changed `ArchiveClients` to generalize the way the server is configured
