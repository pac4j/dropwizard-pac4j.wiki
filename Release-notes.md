See the [pac4j release notes](https://www.pac4j.org/docs/release-notes.html) and [jax-rs-pac4j release notes](https://github.com/pac4j/jax-rs-pac4j/wiki/Release-notes) as well.

### Version 8.1.0
- Updated to jax-rs-pac4j v8.1.0
- Several servlet filters of the same type (e.g. several `servlet.security` entries) are now applied with their own configuration: previously, the configuration of the last one was used for all their mappings
- Only one `globalFilters` entry is supported: the application now fails at startup if several ones are defined (previously, the other ones were silently ignored)
- Indirect clients used in servlet filters now redirect to the identity provider instead of returning a 401 error (JAX-RS requests are still considered as AJAX requests): see `DropwizardAjaxRequestResolver`
- The nested configurations of the `pac4j` section (like the `mapping` of the `callback` and `logout` filters) are now validated: annotate the `pac4j` field of your configuration with `@Valid`
- New `defaultClient` property for the servlet `callback` filter
- **Breaking change**: removed `DefaultFeatureSupport`, `Pac4jMixins`, `Pac4jFeatureSupport` and `Pac4jBundle.supportedFeatures()`, which were no longer used since pac4j is configured by a `ConfigFactory`: the bundle does not customize the application's `ObjectMapper` anymore

### Version 8.0.1
- The session store factory defined by the `ConfigFactory` is no longer overridden ([#674](https://github.com/pac4j/dropwizard-pac4j/pull/674))

### Version 8.0.0
- Updated to pac4j v6
- Removed the `pac4j-config` support: configuration is made with one property of type `ConfigFactory`

### Version 7.0.0
- Update to Dropwizard v5 and JDK 17

### Version 6.0.0
- Update to pac4j v5

### Version 5.0.0

- Updated to Dropwizard v2
- Updated to JDK 11

### Version 4.0.0

- Update to pac4j v4, jee-pac4j v5 and jersey225-pac4j v4

### Version 3.0.0

* Upgrade to pac4j 3.0.0, j2e-pac4j 4.0.0 and jersey225-pac4j 3.0.0
* Fix support for Guice thanks to [ganeshs](https://github.com/ganeshs) ([#43](https://github.com/pac4j/dropwizard-pac4j/issues/43))

### Version 2.3.0

* Upgrade to jersey-pac4j 2.3.0
* Fix support for Guice thanks to [ganeshs](https://github.com/ganeshs) ([#43](https://github.com/pac4j/dropwizard-pac4j/issues/43))

### Version 3.0.0-RC1

* Upgrade to pac4j 3.0.0-RC1, j2e-pac4j 4.0.0-RC1 and jersey225-pac4j 3.0.0-RC1

### Version 2.2.0

* Upgrade to pac4j 2.3.1 and jersey-pac4j 2.2.0

### ~~Version 2.1.0~~: won't be released, 2.0.2 should have been it

### Version 2.0.2

* Upgrade to pac4j 2.1.0, j2e-pac4j 3.0.0 and dropwizard 1.2.0

### Version 2.0.1

* Upgrade to jax-rs-pac4j 2.0.2
* Set headers, cookies and co on the normal response when auth succeeded ([jax-rs-pac4j#29](https://github.com/pac4j/jax-rs-pac4j/pull/29), [#34](https://github.com/pac4j/dropwizard-pac4j/issues/34))
  * **IMPORTANT**: this means that `skipResponse` will also prevent setting those on the normal response

### Version 2.0.0

* Upgrade to jax-rs-pac4j 2.0.0, pac4j 2.0.0 and j2e-pac4j 2.0.0
* Compatible with pac4j-config for property-based configurations ([#27](https://github.com/pac4j/dropwizard-pac4j/issues/27))
* Improved testing with `ResourceTestRule` ([#30](https://github.com/pac4j/dropwizard-pac4j/issues/30))

### Version 2.0.0-RC2

* Upgrade to jax-rs-pac4j 2.0.0-RC2, pac4j 2.0.0-RC2 and j2e-pac4j 2.0.0-RC2
* Upgrade to dropwizard 1.1.0
* Wrongly named setter in 2.0.0-RC1 prevented configuring logout logic ([commit](https://github.com/pac4j/dropwizard-pac4j/commit/db49e17eef05f9751806cfd5db80afefd890d98c))

### Version 2.0.0-RC1

* Upgrade to jax-rs-pac4j 2.0.0-RC1 and pac4j 2.0.0-RC1
* Renamed `FilterConfiguration` to `JaxRsSecurityFilterConfiguration` in `Pac4jFactory` ([#18](https://github.com/pac4j/dropwizard-pac4j/issues/18))

### Version 1.2.1:

* Upgrade to jax-rs-pac4j 1.2.1
* Allow users to change the implementation of `SecurityLogic`, `CallbackLogic` and `ApplicationLogoutLogic` set in pac4j `Config` ([#20](https://github.com/pac4j/dropwizard-pac4j/issues/20))

### Version 1.2.0 (please prefer to use 1.2.1)

* Upgrade to jax-rs-pac4j 1.2.0 and pac4j 1.9.6
* Allow users to change the implementation of `HttpActionAdapter` set in pac4j `Config` ([#21](https://github.com/pac4j/dropwizard-pac4j/issues/21))

### Version 1.1.0:

* Upgrade to jax-rs-pac4j 1.1.0 and pac4j 1.9.5
* `Pac4jFactory` does not use immutable collections anymore ([#14](https://github.com/pac4j/dropwizard-pac4j/issues/14))
* The bundle now enable session management in Jetty **by default** ([#15](https://github.com/pac4j/dropwizard-pac4j/issues/15) [#16](https://github.com/pac4j/dropwizard-pac4j/pull/16))
* The default pac4j client can now be configured ([commit](https://github.com/pac4j/dropwizard-pac4j/commit/34b76199a5456ea1cf0ec7cc6febeac22b767f0d))
* The default pac4j clients for annotations can now be configured ([commit](https://github.com/pac4j/dropwizard-pac4j/commit/34b76199a5456ea1cf0ec7cc6febeac22b767f0d))
* Servlet filters can now be configured on top of Jersey filters ([#12](https://github.com/pac4j/dropwizard-pac4j/pull/12))

### Version 1.0.0:
* This is the first version of the library, based on pac4j 1.9.4 and jax-rs-pac4j 1.0.0.
* Setup everything needed for protecting Jersey resources (based on jax-rs-pac4j)
* Provides configuration parsing to populate the pac4j configuration