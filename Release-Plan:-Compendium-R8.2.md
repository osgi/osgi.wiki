This is the Release Plan for Compendium Release 8.2 (R8.2).

## Content Plan

### New specifications:

| Specification Name | Spec | TCK | Impl |
|--------------------|------|-----|------|
|[Jakarta WebSocket Whiteboard](https://github.com/osgi/osgi/wiki/Release:-Jakarta-WebSocket-Whiteboard-1.0) | Spec: 0% | TCK: 0% | Impl: 0% |
|[Jakarta XML Web Services Whiteboard](https://github.com/osgi/osgi/wiki/Release:-Jakarta-XML-Web-Services-Whiteboard-1.0) | Spec: 40% | TCK: 0% | Impl: 40% |


### Existing specifications with updates

| Specification Name | Spec | TCK | Impl |
|--------------------|------|-----|------|
|[Typed Event Service Specification 1.1](https://github.com/osgi/osgi/wiki/Release:-Typed-Event-Service-Specification-1.1)|90%|0%|90%|

### Existing specifications unchanged from Compendium R8.1

TODO - fill in this section with links

### Other updates

None currently - TODO, check this is true and no errata have been fixed since the 8.1 tag

## Milestone Builds

Compendium R8.2 must be [continuously built](https://github.com/osgi/osgi/actions/workflows/cibuild.yml) in OSGi Specification Project's GitHub repo via its GitHub Actions build. This requires updating the release version being used.

Snapshot API artifacts are also continuously released to <https://oss.sonatype.org/content/repositories/snapshots/> under the `org.osgi` group id. All artifacts of a CI build are available in the build artifact named `OSGi-Generated-Repo`.

The HTML version of the draft specification is continuously built and available at <https://osgi.github.io/osgi/cmpn/>.

RC artifacts of the new and updated API jars will be released to Maven Central to enable the compatible implementations to use these API artifacts to build and release RC/Milestone artifacts to Maven Central for our build to consume as the compatible implementations.

## Release Approval Ballot

The Specification Committee Ballot will be called when sufficient updates are ready

| Representative | Representative for: | Vote |
| -- | -- | -- |
|  | Total | 0 |
