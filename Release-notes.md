See the [pac4j release notes](http://www.pac4j.org/docs/release-notes.html) and [jax-rs-pac4j release notes](https://github.com/pac4j/jax-rs-pac4j/wiki/Release-Notes) as well.

### Version 2.0.0-RC1 (Unreleased)

* Upgrade to jax-rs-pac4j 2.0.0-RC1 and pac4j 2.0.0-RC1
* Renamed `FilterConfiguration` to `JaxRsSecurityFilterConfiguration` in `Pac4jFactory` ([#18](https://github.com/pac4j/dropwizard-pac4j/issues/18))
* `ApplicationLogoutFilter` becomes `LogoutFilter` and handles both application and identity provider logouts

### Version 1.2.1:

* Upgrade to jax-rs-pac4j 1.2.1

### Version 1.2.0:

* Upgrade to jax-rs-pac4j 1.2.0 and pac4j 1.9.6
* Allow users to change the implementation of `HttpActionAdapter` set in pac4j `Config` ([#21](https://github.com/pac4j/dropwizard-pac4j/issues/21))
* Allow users to change the implementation of `SecurityLogic`, `CallbackLogic` and `ApplicationLogoutLogic` set in pac4j `Config` ([#20](https://github.com/pac4j/dropwizard-pac4j/issues/20))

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