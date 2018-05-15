# Introduction

InfoArchive 16EP3 comes with a new approach for setting up the system: _declarative configuration_. A single [YAML](http://www.yaml.org/spec/1.2/spec.html) file lists configuration objects and the values of their properties.

The SDK offers support for declarative configuration via `YamlBasedApplicationConfigurer`. This implementation of `ApplicationConfigurer` can be passed into `ArchiveClients.configuringApplicationUsing()` to set up a connection to an InfoArchive server and automatically configure it. You may use a `YamlBasedApplicationConfigurer` anywhere you previously used a `PropertiesBasedApplicationConfigurer`. See [sample 3](https://github.com/Enterprise-Content-Management/infoarchive-sip-sdk/blob/master/samples/sample-3-ingest/src/main/java/com/opentext/ia/sdk/sample/ingest/YamlSipIngester.java) for an example of how to use `YamlBasedApplicationConfigurer`.

When `YamlBasedApplicationConfigurer` configures an InfoArchive server it will detect whether that server supports declarative configuration. If so, it lets the server import the YAML and configure itself. If not, it falls back to the client-side configuration approach that was used in previous versions of the SDK. This approach is slower and also more limited: it can handle only a single application and holding per YAML file.


# Syntax

An InfoArchive configuration file must be valid [YAML](http://www.yaml.org/spec/1.2/spec.html). This section describes how that YAML structure is mapped to configuration objects.


## Version
Identify the version of the configuration format so that we can properly handle its evolution:

    version: 1.0.0

The value is a [semantic version](https://iigwiki.corp.emc.com:8443/http:). If it is omitted, `1.0.0` is assumed.


## Single top-level object

At the top level of the YAML file, define objects that correspond to configurable resource types. If only a single object is to be configured, use the singular name of the resource:

    tenant:
      name: INFOARCHIVE

Most top-level objects have a name that identifies them.


## Properties

At lower levels, set values for the object's properties using name/value pairs:

    application:
      name: PhoneCalls
      category: Customer Support
      description: The application has customer support phone calls history
      type: ACTIVE_ARCHIVING
      archiveType: SIP
      metadataCacheSize: 0


## Enum values

Some properties can only take on a value from a predefined set. These values are constants and thus written in all uppercase letters. In the configuration file, optionally specify these values using all lowercase letters and replacing underscores with spaces:

    application:
      name: PhoneCalls
      category: Customer Support
      description: The application has customer support phone calls history
      type: active archiving
      archiveType: sip
      metadataCacheSize: 0


## Secrets

Some properties take on values that are secrets, like passwords or encryption keys. It's important to protect this sensitive information. For instance, use TLS when sending a configuration file to the server. You may want to store them encrypted locally, and only decrypt them for sending.

The server will not export secrets.


## References to objects

Refer to another object by its name:
    space:
      name: PhoneCalls-space

    spaceRootLibrary:
      name: PhoneCalls-space-root-library
      space: PhoneCalls-space 

A YAML file must be complete in the sense that all objects that are being referenced must also be
present in the file. For instance, when configuring a space that points to an application, there MUST be
a section in the YAML file that describes the application. This doesn't mean that that description must be complete, see the section _Preventing overwrites_ below.


## Pre-existing objects

Some objects must already exist in InfoArchive before processing the configuration file and should not be changed. Include them in the configuration so that they can be referenced, but indicate that they're not to be touched:

    fileSystemRoot:
      name: defaultFileSystemRoot
      configure: use existing   # Only used for referencing, must already exist

For more information on the `configure` pseudo-property, see the section _Preventing Overwrites_ below.


## Multiple top-level objects

To describe multiple objects of the same resource type, use the plural form with a sequence:

    auditEvents:
    - name: partial_dispose
      type: aip
    - name: apply
      type: retention_policy
    - name: remove
      type: retention_policy
    - name: apply
      type: hold
    - name: remove
      type: hold

Or use the name of the object as a YAML key:

    stores:
      file_store:
        fileSystemFolder: PhoneCalls-folder
        type: filesystem
        status: online
        storeType: regular
      result_store:
        fileSystemFolder: PhoneCalls-result-folder
        type: filesystem
        status: online
        storeType: result

The singular form and both plural forms are supported on all levels, not just at the top.


## External content

Some objects have content: the value of some of their properties are coherent files in and of themselves, like XQueries or XML Schemas. Include them in the configuration using a `content` property and a [literal block](https://learnxinyminutes.com/docs/yaml/):

    appExportPipelines:
      PhoneCalls-search-results-xsl-with-content-gzip-pipeline:
        description: gzip envelope for xsl csv export
        outputFormat: csv
        content:
          format: xml
          text: |
            <p:declare-step version="1.0" xmlns:p="http://www.w3.org/ns/xproc" xmlns:ia="http://infoarchive.emc.com/xproc" name="main">
              <p:input port="source" sequence="true" />
              <p:input port="parameters" kind="parameter" />
              <p:input port="stylesheet" />
              <p:option name="xslResultFormat" required="true" />
              <ia:filter-search-results exportContent="true" name="filtered">
                <p:input port="source">
                  <p:pipe step="main" port="source" />
                </p:input>
              </ia:filter-search-results>
              <ia:xslt name="xslt">
                <p:with-option name="xslResultFormat" select="$xslResultFormat" />
                <p:input port="source">
                  <p:pipe step="filtered" port="result" />
                </p:input>
                <p:input port="stylesheet">
                  <p:pipe step="main" port="stylesheet" />
                </p:input>
              </ia:xslt>
              <ia:gzip>
                <p:input port="source">
                  <p:pipe step="xslt" port="result" />
                  <p:pipe step="xslt" port="resources" />
                  <p:pipe step="filtered" port="content" />
                </p:input>
              </ia:gzip>
              <ia:store-export-result>
                <p:with-option name="format" select="$xslResultFormat" />
              </ia:store-export-result>
            </p:declare-step>

The content object can either be a sequence, for those objects that support multiple content objects, or it can be a single object.

The advantage of inlining content this way is that the configuration is self-contained. The downsides, however, are that the configuration file can become quite large and that it mixes different media types (YAML, XML, XSLT, XML Schema, XQuery, XProc, HTML), which isn't well-supported by editors.

To mitigate these issues, place the content in an external resource:

    appExportPipelines:
      PhoneCalls-search-results-xsl-with-content-gzip-pipeline:
        description: gzip envelope for xsl csv export
        outputFormat: csv
        content:
          format: xml
          resource: search-results-xsl-with-content-gzip-pipeline.xpl

The resource must be resolvable from the configuration's location: in the same ZIP file or part of the same multipart HTTP request when submitted to an InfoArchive Server, or in the same directory when processed by a client like the SDK.


## Defaults

Some properties can be omitted from the configuration, in which case they take on default values. This reduces the amount of boilerplate code and duplication in the configuration. 


### Default references

Omit references when there is only a single object defined of the appropriate type:

    space:
      name: PhoneCalls-space

    spaceRootLibrary:
      name: PhoneCalls-space-root-library
      # This can be omitted:
      # space: PhoneCalls-space

Or when there are multiple objects and exactly one is marked as the default:

    stores:
      file_store:
        default: true   # This object is the default when no reference is specified
        fileSystemFolder: PhoneCalls-folder
        type: filesystem
        status: online
        storeType: regular
      result_store:
        fileSystemFolder: PhoneCalls-result-folder
        type: filesystem
        status: online
        storeType: result
 
    holding:
      name: PhoneCalls
      # These can be omitted:
      # sipStore: file_store
      # ciStore: file_store
      # xmlStore: file_store
      # renditionStore: file_store
      # managedItemStore: file_store
      # xdbStore: file_store
      # logStore: file_store


### Default properties

Many objects have properties that take on the same value in a large percentage of cases. Omit these properties from the configuration if you want them to take on their default values. See the InfoArchive documentation for a list of properties and their default values.


## Namespaces and queries

Queries form an important part of the configuration, but not everybody working with InfoArchive is well-versed in XQuery. To reduce the steepness of the learning curve and also to reduce duplication, we separate queries into two parts:
1. In the first part, we refer to namespaces by their prefix. Each referenced namespace will be translated into a declare namespace line.
1. The second part is the rest of the XQuery. In some cases, this is simply an XPath, which is easier to understand for XQuery novices than the whole thing.

The two parts are combined into a proper XQuery behind the scenes. Specify the parts using the namespace and text properties:
    namespaces:
    - prefix: sip
      uri: urn:x-emc:ia:schema:sip:1.0

    xdbLibraryPolicy:
      name: PhoneCalls-xdb-library-policy
      aipQuota: 10
      aiuQuota: 100
      closeMode: close hint date
      closeHintDateQuery:
        namespace: sip
        text: /sip:sip/sip:dss/sip:production_date/text()
      pKeyQuery:
        namespace: sip
        text: year-from-dateTime(xs:dateTime(/sip:sip/sip:dss/sip:production_date/text()))
      closePeriod: 2

Namespaces are referenced by prefix rather than by name. A query can specify one using the singular namespace or multiple using the plural namespaces and a sequence.


## Configuration model simplifications

Some objects are a bit hard to configure in their present form. Declarative configuration offers some simplifications that make those objects easier to specify where manually editing them: `pdi`, `resultConfigurationHelper`, and `ingest`.

Since most of these objects would be copied from the sample applications shipped with InfoArchive and their content would live in external files, we won't go into any details here. See the InfoArchive documentation for how these objects can be represented in YAML.


## Preventing overwrites

There are use cases where you don't want to blindly overwrite values (e.g. for passwords), or don't have the permission to update objects. For such use cases, you can add a special property configure to the object that indicates if and how the object should be configured:

| Value of `configure` | Meaning |
| -------------------- | ------- |
| `create or update` | When the object doesn't exist, create it. Otherwise, update it to the given properties. _This is the default and can be omitted._ |
| `create` | When the object doesn't exist, create it. Otherwise, do nothing. |
| `use existing` | When the object doesn't exist, raise an error. Otherwise, use it. In this case, only the name property is used to look up the object, all other properties are ignored. |
| `ignore` | Completely ignore this configuration. Combined this with a property to conditionally configure an object. |
