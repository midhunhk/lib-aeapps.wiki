## Version 4.0

### Modules
The cross dependencies of the new modules is visualized using [moon shine](https://github.com/midhunhk/moon-shine) project below.

![Modules](https://github.com/midhunhk/ae-apps-library/blob/juneberry/docs/resources/architecture.png)

### SMS API
The access to SMS API of Android previously supported with `SMSManager` has been changed to the `SmsApiGateway` classes and interfaces.

The following classes have been created as part of this implementation with the package `com.ae.apps.lib.api.sms`

| Class Name | Description |
| ---------  | ----------- |
| SmsApiGateway | An interface that defines the API |
| SmsApiConstants | Contains public and internal constants used by the API |
| AbstractSmsApiGateway | Provides some basic implementation of the API |
| SmsApiGatewayImpl | An implementation of the API |
| SmsApiUtils | Contains some utility functions used by the API |