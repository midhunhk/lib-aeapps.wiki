# What the publishing setup was before 5.0

Up to 4.1, publishing used two third-party Gradle plugins:
 - `com.jfrog.bintray` (gradle-bintray-plugin:1.2) to upload to Bintray/JCenter. It was added in July 2017 (“publish lib to jcenter”).
 - `com.github.dcendents.android-maven` (android-maven-gradle-plugin:2.1), applied in every module with group and archivesBaseName set. This is what JitPack used to build the multi-module artifacts, set up in September 2018 (“publish as multiple modules”).
 - The build also pulled dependencies from `jcenter()`, and ran on Gradle 6.5.

## What caused the decision

JCenter and Bintray were shut down. JFrog announced the sunset in February 2021, and Bintray stopped accepting uploads in May 2021. The bintray plugin had nowhere to publish to, and jcenter() became a dead repository.
android-maven-gradle-plugin was abandoned. It relied on Gradle’s old maven plugin, which Gradle 7 removed. So once the project needed a newer Gradle and AGP, the plugin that JitPack’s multi-module publishing depended on stopped working.

## Steps taken to resolve it

1. Remove the dead plugins and upgrade the toolchain
* Removed jcenter(), the bintray plugin and the android-maven plugin from the root build; added mavenCentral().
* Commented out apply plugin: 'com.github.dcendents.android-maven' in every module.
* Gradle 6.5 → 8.0, and added the namespace that AGP 8 requires in each module.
* Left a commented-out maven-publish block in core as the intended replacement.
* Started the 5.0 (Lingonberry) changelog with the note “breaking changes to API (if able to publish)”

2. Prove maven-publish worked on JitPack with a single module
* Cut settings.gradle down to utilities only, commenting out every other module and the sample.
* Moved repositories into settings.gradle (pluginManagement / dependencyResolutionManagement).
* Added jitpack.yml with jdk: openjdk17, since AGP 8 needs JDK 17 and JitPack defaulted to an older one.
* Applied maven-publish with a release publication built from components.release.

3. Settle the publication shape (de0ef20, 0f79b21, same day)
* Tried the Maven group/artifact IDs, then switched to the JitPack ones (com.github.midhunhk.lib-aeapps).
* Added singleVariant('release') in the android.publishing block, which AGP 8 requires before a component exists to publish.

4. Add the modules back in steps
* “add back modules”: contacts-api, multi-contact, and the new aeapps umbrella.
* “add back all modules”: runtime-permissions, database-helpers, billing-client, sms-api, and the sample.
* Alpha tags v5.0.0-alpha.02 through .12 were all cut that day, consistent with checking each step on JitPack.

5. Clean-up that followed
* removed Travis CI.
* migrated the build to Kotlin DSL (#38), which produced the buildSrc constants and the per-module afterEvaluate { publishing { … } } blocks.