# Resolver Hook Service Specification 1.0

The module layer is responsible for the resolve operation that wires requirements (Import-Package, Require-Bundle etc.) to capabilities (Export-Package, Bundle-SymbolicName/Bundle-Version etc.). The resolve operation is designed to work stand-alone but in certain use cases it is important to be able to influence the resolver's decisions. This specification defines a Resolver Hook Factory service that allows third party bundles to influence the resolve operation. Primary use cases for this hook are scoping of groups of bundles. However, the hooks also allows bundle to find out about, and control, the resolve operation for other purposes. 

* [Release Record](https://projects.eclipse.org/projects/technology.osgi/releases/1.0-resolver-hook-service)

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
