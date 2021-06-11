# Permission Admin Service Specification 1.2

In the Framework, a bundle can have a single set of permissions. These permissions are used to verify that a bundle is authorized to execute privileged code. For example, a FilePermission defines what files can be used and in what way.

The policy of providing the permissions to the bundle should be delegated to a Management Agent. For this reason, the Framework provides the Permission Admin service so that a Management Agent can administrate the permissions of a bundle and provide defaults for all bundles. 

* Release Record

* Specification Document (PDF)

* Specification Document (HTML)

* Javadoc

* TCK

* API
  * [org.osgi:org.osgi.service.permissionadmin:1.2.1](https://search.maven.org/remotecontent?filepath=org/osgi/org.osgi.service.permissionadmin/1.2.1/org.osgi.service.permissionadmin-1.2.1.jar)

## Compatible Implementations

* Eclipse Equinox Framework 3.16.200
  * [org.eclipse.platform:org.eclipse.osgi:3.16.200](https://search.maven.org/remotecontent?filepath=org/eclipse/platform/org.eclipse.osgi/3.16.200/org.eclipse.osgi-3.16.200.jar)

# Ballots

## Plan Review

This Specification's Plan Review was covered by the [Core Release 8 Release Plan Review](https://github.com/osgi/osgi/wiki/Release-Plan:-Core-R8#release-review).

## Release Review

The Specification Committee Ballot is to be called.