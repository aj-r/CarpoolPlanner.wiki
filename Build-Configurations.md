Each project currently has 2 configurations: Debug and Release. In the current state of the projects, it is very important that you build with the correct configuration.

# Debug

This configuration should be used for development. It targets your local database, so you need to create a database on your development machine in order to use it.

# Release

This configuration should **only** be used for the released application. It targets the live database, so be very careful when building with this configuration.

# Notes

Sometime I want to split web.config into 2 separate config files (web.config and location.config). With this setup, location.config is different on the development machine and the server. This would allow us to copy up only web.config (not location.config) when publishing a new version, and thus the target database can be driven by location.config instead of by the build configuration, which is better.
