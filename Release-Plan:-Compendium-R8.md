This is the Release Plan for Compendium Release 8 (R8).

## Content Plan

[Project Board](https://github.com/osgi/osgi/projects/1)

* New specifications:
  * [Service Layer API for oneM2M™ 1.0](https://github.com/osgi/osgi/wiki/Release:-Service-Layer-API-for-oneM2M-1.0)
  * [Typed Event Service Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Typed-Event-Service-Specification-1.0)
  * [Feature Service Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Feature-Service-Specification-1.0)

* Existing specifications with updates
  * [Declarative Services Specification 1.5](https://github.com/osgi/osgi/wiki/Release:-Declarative-Services-Specification-1.5)
    * Condition support
    * `AnyService` support
    * `Optional` support for field and constructor injection
  * [Promises Specification 1.2](https://github.com/osgi/osgi/wiki/Release:-Promises-Specification-1.2)
    * Support for creating a Promise resolved by a CompletionStage and creating a CompletionStage resolved by a Promise
    * PromiseFactory options to require callbacks on executor threads
    * PromiseFactory method to create a new Promise resolved with a specified Promise
  * [Log Stream Provider Service Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Log-Stream-Provider-Service-Specification-1.0)
    * Separated out of the Log Service Specification (which was moved into Core R8)

* Existing specifications unchanged from Compendium R7
  * [Remote Services Specification 1.1](https://github.com/osgi/osgi/wiki/Release:-Remote-Services-Specification-1.1)
  * [Http Service Specification 1.2](https://github.com/osgi/osgi/wiki/Release:-Http-Service-Specification-1.2)
  * [Device Access Specification 1.1](https://github.com/osgi/osgi/wiki/Release:-Device-Access-Specification-1.1)
  * [Configuration Admin Service Specification 1.6](https://github.com/osgi/osgi/wiki/Release:-Configuration-Admin-Service-Specification-1.6)
  * [Metatype Service Specification 1.4](https://github.com/osgi/osgi/wiki/Release:-Metatype-Service-Specification-1.4)
  * [Preferences Service Specification 1.1](https://github.com/osgi/osgi/wiki/Release:-Preferences-Service-Specification-1.1)
  * [User Admin Service Specification 1.1](https://github.com/osgi/osgi/wiki/Release:-User-Admin-Service-Specification-1.1)
  * [Wire Admin Service Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Wire-Admin-Service-Specification-1.0)
  * [Device Service Specification for UPnP™ Technology 1.2](https://github.com/osgi/osgi/wiki/Release:-Device-Service-Specification-for-UPnP-Technology-1.2)
  * [Event Admin Service Specification 1.4](https://github.com/osgi/osgi/wiki/Release:-Event-Admin-Service-Specification-1.4)
  * [Dmt Admin Service Specification 2.0](https://github.com/osgi/osgi/wiki/Release:-Dmt-Admin-Service-Specification-2.0)
  * [Remote Service Admin Service Specification 1.1](https://github.com/osgi/osgi/wiki/Release:-Remote-Service-Admin-Service-Specification-1.1)
  * [JTA Transaction Services Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-JTA-Transaction-Services-Specification-1.0)
  * [Data Service Specification for JDBC 1.0](https://github.com/osgi/osgi/wiki/Release:-Data-Service-Specification-for-JDBC-1.0)
  * [JNDI Services Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-JNDI-Services-Specification-1.0)
  * [JPA Service Specification 1.1](https://github.com/osgi/osgi/wiki/Release:-JPA-Service-Specification-1.1)
  * [Web Applications Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Web-Applications-Specification-1.0)
  * [Coordinator Service Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Coordinator-Service-Specification-1.0)
  * [Repository Service Specification 1.1](https://github.com/osgi/osgi/wiki/Release:-Repository-Service-Specification-1.1)
  * [Service Loader Mediator Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Service-Loader-Mediator-Specification-1.0)
  * [Common Namespaces Specification 1.2](https://github.com/osgi/osgi/wiki/Release:-Common-Namespaces-Specification-1.2)
  * [REST Management Service Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-REST-Management-Service-Specification-1.0)
  * [Asynchronous Service Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Asynchronous-Service-Specification-1.0)
  * [Http Whiteboard Specification 1.1](https://github.com/osgi/osgi/wiki/Release:-Http-Whiteboard-Specification-1.1)
  * [Transaction Control Service Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Transaction-Control-Service-Specification-1.0)
  * [Cluster Information Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Cluster-Information-Specification-1.0)
  * [Configurator Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Configurator-Specification-1.0)
  * [JAX-RS Whiteboard Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-JAX-RS-Whiteboard-Specification-1.0)
  * [XML Parser Service Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-XML-Parser-Service-Specification-1.0)
  * [Push Stream Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Push-Stream-Specification-1.0)
  * [Converter Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Converter-Specification-1.0)

* Existing specifications added unchanged from Enterprise R7 and Residential R6
  * [CDI Integration Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-CDI-Integration-Specification-1.0)
  * [Residential Device Management Tree Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Residential-Device-Management-Tree-Specification-1.0)
  * [TR-157 Amendment 3 Software Module Guidelines 1.0](https://github.com/osgi/osgi/wiki/Release:-TR-157-Amendment-3-Software-Module-Guidelines-1.0)
  * [TR069 Connector Service Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-TR069-Connector-Service-Specification-1.0)
  * [Device Service Specification for EnOcean™ Technology 1.0](https://github.com/osgi/osgi/wiki/Release:-Device-Service-Specification-for-EnOcean-Technology-1.0)
  * [Device Abstraction Layer Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Device-Abstraction-Layer-Specification-1.0)
  * [Device Abstraction Layer Functions Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Device-Abstraction-Layer-Funtions-Specification-1.0)
  * [Network Interface Information Service Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Network-Interface-Information-Service-Specification-1.0)
  * [Resource Monitoring Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Resource-Monitoring-Specification-1.0)
  * [USB Information Device Category Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-USB-Information-Device-Category-Specification-1.0)
  * [Serial Device Service Specification 1.0](https://github.com/osgi/osgi/wiki/Release:-Serial-Device-Service-Specification-1.0)
  * [Device Service Specification for ZigBee™ Technology 1.0](https://github.com/osgi/osgi/wiki/Release:-Device-Service-Specification-for-ZigBee-Technology-1.0)

* Other updates
  * Removal of Initial Provisioning Specification - [tracking issue](https://github.com/osgi/osgi/issues/155)
  * Bug fixes and clarifications including errata fixes


## Milestone Builds

Compendium R8 is currently [continuously built](https://github.com/osgi/osgi/actions/workflows/cibuild.yml) in OSGi Specification Project's GitHub repo via its GitHub Actions build.

Snapshot API artifacts are also continuously released to <https://oss.sonatype.org/content/repositories/snapshots/> under the `org.osgi` group id. All artifacts of a CI build are available in the build artifact named `OSGi-Generated-Repo`.

The HTML version of the draft specification is continuously built and available at <https://osgi.github.io/osgi/cmpn/>.

RC artifacts of the new and updated API jars will be released to Maven Central to enable the compatible implementations to use these API artifacts to build and release RC/Milestone artifacts to Maven Central for our build to consume as the compatible implementations.

## Release Plan Review Ballot

The Specification Committee Ballot concluded successfully on 2021-05-31 with the following results.

| Representative | Representative for: | Vote |
| -- | -- | -- |
| David Bosschaert | Participant Members | +1 |
| Ray Augé | Participant Members | +1 |
| Kai Hackbarth | Bosch | +1 |
| BJ Hargrave | IBM | +1 |
| Jürgen Albert | Data in Motion | +1 |
|  | Total | 5 |

## Release Review

The project team plans to complete the [specification version](https://www.eclipse.org/projects/efsp/#efsp-version-lifecycle) by Sep 13, 2021 and commence the [Release review](https://www.eclipse.org/projects/efsp/#efsp-reviews-release).

## Release Approval Ballot

The Specification Committee Ballot commenced on 2021-10-04 and successfully concluded on 2021-10-11.

| Representative | Representative for: | Vote |
| -- | -- | -- |
| David Bosschaert | Participant Members | +1 |
| Jürgen Albert | Data in Motion | +1 |
| BJ Hargrave | IBM | +1 |
| Ray Augé | Participant Members | +1 |
| Kai Hackbarth | Bosch | +1 |
| Tim Ward | Committer Members | +1 |
| Christer Larsson | Makewave | +1 |
| James Hunt | aicas | +1 |
|  | Total | 8 |