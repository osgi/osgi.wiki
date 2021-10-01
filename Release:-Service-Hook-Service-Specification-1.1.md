# Service Hook Service Specification 1.1

The OSGi framework has built-in support for the normal service primitives: publish, find, and bind. Despite their simplicity, these primitives are surprisingly powerful and have become quite popular. However, these primitives operate on information that is not completely visible to the bundles. For example, it is impossible to find out what services are being waited upon by other bundles. This information can be useful to provide a service just in time to that bundle. Additionally, it is also not possible to allow bundles functionality that interacts with the service engine. For example, a bundle could proxy another service but to do this transparently, it is required to hide the original service and offer the proxy only to a specific bundle. With the current primitives this is also not possible.

Therefore, this service hook specification provides a number of new mechanisms that closely interact with the service engine. These interactions are not intended for use by application bundles. The service primitives appear simple but require surprisingly complex code to make them appear simple to the bundle developer. Modifying the behavior of the service engine requires developers to closely follow the semantics of the OSGi service model and this is often hard, requiring a significant amount of code.

However, the service hooks provide a more symmetric model for service based programming that can act as a multiplier for the framework. The basic framework provides a powerful service engine and this specification allows a bundle to interact with this service engine 

* [Release Record](https://projects.eclipse.org/projects/technology.osgi/releases/1.1-service-hook-service)

* [Specification Document (Core Release 8 PDF)](https://github.com/osgi/materials/raw/a42580325815a8112a18b358585e96d4dd3b8a15/Core%20Release%208%20(EFSP)/osgi.core-8.0.0.pdf)

* [Specification Document (Core Release 8 HTML zip)](https://github.com/osgi/materials/raw/a42580325815a8112a18b358585e96d4dd3b8a15/Core%20Release%208%20(EFSP)/osgi.core-8.0.0-html.zip)

* [TCK](https://github.com/osgi/materials/raw/a42580325815a8112a18b358585e96d4dd3b8a15/Core%20Release%208%20(EFSP)/repo/org/osgi/osgi.tck.core/8.0.0/osgi.tck.core-8.0.0.jar)

* API
  * [org.osgi:org.osgi.framework:1.10.0](https://search.maven.org/remotecontent?filepath=org/osgi/org.osgi.framework/1.10.0/org.osgi.framework-1.10.0.jar)

## Compatible Implementations

* Eclipse Equinox Framework 3.16.200
  * [org.eclipse.platform:org.eclipse.osgi:3.16.200](https://search.maven.org/remotecontent?filepath=org/eclipse/platform/org.eclipse.osgi/3.16.200/org.eclipse.osgi-3.16.200.jar)

# Ballots

## Plan Review

This Specification's Plan Review was covered by the [Core Release 8 Release Plan Review](https://github.com/osgi/osgi/wiki/Release-Plan:-Core-R8#release-review).

## Release Review

The [Specification Committee Ballot](https://github.com/osgi/osgi/wiki/Release-Plan:-Core-R8#release-approval-ballot) to release has successfully concluded.
