# Weaving Hook Service Specification 1.1

Bytecode weaving is a popular technique that transforms class files to provide additional functionality. This is a powerful technique that, when used with care, can significantly reduce the coding effort for mundane programming chores.

This specification provides a means for a handler bundle to intercept any bundle class loading calls in the framework, transform the byte codes, and add new dynamic imports. A means for observing the final weaving results, both before and after they take effect, is also provided. 

* [Release Record](https://projects.eclipse.org/projects/technology.osgi/releases/1.1-weaving-hook-service)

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
