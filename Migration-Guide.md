## Summary
Due to change in structure of the project, the following tips would help anyone using pre v 4.0 library to be able to 
migrate to the latest version. Keep in mind that this guide is still being updated and is subject to modification as 
the APIs are being finalized. 

## Table of Contents
1. [Java Components](#java-coponents)
    1. [Package Name](#package-name-change)
    2. [Modules](#modules)
    3. [Access SMS API](#access-sms-api)
    4. [Access Contacts API](#access-contacts-api)
2. [Resources](#resources)
    1. [Resource File](#resource-file)
    2. [Dimensions](#dimensions)
3. [Third Example](#third-example)

## Java Components
### Package Name Change
Previously all the java components were available under the package `com.ae.apps.common`. 
Starting from version 4.0, these would be available under `com.ae.apps.lib`. The main reason for the change is it was confusing at times to differentiate from application specific code and library code.

### Modules
All the functionality provided by the library are separated into different modules.

  - core
    - custom views
    - sms api
  - contacts api
  - multicontact
  - database helpers
  - runtime permissions
  - mocks
  - utilities

Either all the modules could be referenced by a project or only required modules instead.

### Access SMS API
Include the core library and change the implementation as documented below.

`implementation 'com.github.midhunhk.ae-apps-library:core:<version>'`

| Old Component | New Component |
| ------------- | ------------- |
| SMSManager    | SmsApiGateway |

> The old implementation used the name as `SMSManager`, which is the same name as a core Android class. As well as since it is not "managing any SMS", it was decided to change the naming to `ApiGateway` and re-architect the implementation.

### Access Contacts API
Include the contacts-api library and change the implementation as documented below.

`implementation 'com.github.midhunhk.ae-apps-library:contacts-api:<version>'`

| Old Component  | New Component     |
| -------------- | ----------------- |
| ContactManager | ContactApiGateway |

> Since the old implementation didn't actually "manage any contacts", it has been re-architected as an `ApiGateway` since it provides an abstraction over the Contacts API of Android.

> Call one of the initialize methods to have the library read and cache all contacts locally and then perform other operation on the API.

[^Top](#table-of-contents)

## Resources
### Resource file
The following animation resources were renamed to follow consistent.

| Old name | New name |
| -------- | -------- |
| fade_in.xml | anim_fade_in.xml |
| slide_in_top.xml | anim_slide_in_top.xml |

### Dimensions
The dimension values that were supplied from the library were inconsistent and same values were being used 
for both margin and padding. The following table lists the old dimensions and their values.

| Old Dimen | Value |
| --------- |------:|
| margin_small | 6dp |
| margin_medium | 12dp |
| margin_large | 18dp |
| margin_extra_large | 32dp |
| margin_extra_extra_large | 48dp |
| padding_small | 6dp |
| padding_medium | 12dp |
| padding_large | 18dp |
| margin_horizontal | 30dp |
| card_margin | 6dp |
| card_padding | 3dp |

Refer to the below table and update your references as applicable.

| New Dimen | Value |
| --------- |------:|
| unit_xxs  | 1dp |
| unit_xs  | 2dp |
| unit_s  | 4dp |
| unit_m  | 8dp |
| unit_l  | 16dp |
| unit_xl  | 32dp |
| unit_xxl  | 48dp |

[^Top](#table-of-contents)