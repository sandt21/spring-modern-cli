# spring-modern-cli
spring project
- utilities and helpers

<!-- docs:deployment:6416bc0c -->
## Deployment

Keep deployment steps repeatable so any revision can be rolled back.

- Check the startup log and the health endpoint.
- Apply configuration changes before restarting the service.
<!-- /docs:deployment:6416bc0c -->

<!-- docs:development:f88a7436 -->
## Development

A clean checkout plus the checks below is usually enough to reproduce a reported issue.

spring project

- Verify the change manually when tests cannot cover it.
- Update the documentation when the interface changes.
- Build the project from a clean checkout.
<!-- /docs:development:f88a7436 -->
