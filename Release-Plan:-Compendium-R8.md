This is the Release Plan for Compendium Release 8 (R8).

## Content Plan

[Project Board](https://github.com/osgi/osgi/projects/1)

* New specifications:

  * Service Layer API for oneM2M - [tracking issue](https://github.com/osgi/osgi/issues/167) [draft specification](https://osgi.github.io/osgi/cmpn/service.onem2m.html)
  * Features Specification - [tracking issue](https://github.com/osgi/osgi/issues/186) [draft specification](https://osgi.github.io/osgi/cmpn/util.features.html)
  * Typed Event Service Specification - [tracking issue](https://github.com/osgi/osgi/issues/183) [draft specification](https://osgi.github.io/osgi/cmpn/service.typedevent.html)

* Existing specifications added unchanged from Enterprise R7 and Residential R6

  * CDI Integration Specification
  * Service Layer API for oneM2M™
  * Residential Device Management Tree Specification
  * TR-157 Amendment 3 Software Module Guidelines
  * TR069 Connector Service Specification
  * Device Service Specification for EnOcean™ Technology
  * Device Abstraction Layer Specification
  * Device Abstraction Layer Functions Specification
  * Network Interface Information Service Specification
  * Resource Monitoring Specification
  * USB Information Device Category Specification
  * Serial Device Service Specification
  * Device Service Specification for ZigBee™ Technology

* Minor version updates
  * Declarative Services Specification 1.5 - [draft specification](https://osgi.github.io/osgi/cmpn/service.component.html)
    * Condition support - [draft specification](https://osgi.github.io/osgi/cmpn/service.component.html#service.component-satisfying.condition)
    * `AnyService` support - [draft specification](https://osgi.github.io/osgi/cmpn/service.component.html#service.component-anyservice)
    * `Optional` support for field and constructor injection
  * Promises Specification 1.2 - [draft specification](https://osgi.github.io/osgi/cmpn/util.promise.html)
    * Support for creating a Promise resolved by a CompletionStage and creating a CompletionStage resolved by a Promise
    * PromiseFactory options to require callbacks on executor threads
    * PromiseFactory method to create a new Promise resolved with a specified Promise
  * Log Stream Provider Service Specification 1.0 - [draft specification](https://osgi.github.io/osgi/cmpn/service.log.stream.html)
    * Separated out of the Log Service Specification (which was moved into Core R8)

* Other updates
  * Removal of Initial Provisioning Specification - [tracking issue](https://github.com/osgi/osgi/issues/155)
  * Bug fixes and clarifications including errata fixes


## Milestone Builds

Compendium R8 is currently [continuously built](https://github.com/osgi/osgi/actions/workflows/cibuild.yml) in OSGi Specification Project's GitHub repo via its GitHub Actions build.

Snapshot API artifacts are also continuously released to <https://oss.sonatype.org/content/repositories/snapshots/> under the `org.osgi` group id. All artifacts of a CI build are available in the build artifact named `OSGi-Generated-Repo`.

The HTML version of the draft specification is continuously built and available at <https://osgi.github.io/osgi/cmpn/>.

## Release Review

The project team plans to complete the [specification version](https://www.eclipse.org/projects/efsp/#efsp-version-lifecycle) by Sep 13, 2021 and commence the [Release review](https://www.eclipse.org/projects/efsp/#efsp-reviews-release).
