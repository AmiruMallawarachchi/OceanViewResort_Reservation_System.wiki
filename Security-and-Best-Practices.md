# Security and Best Practices

### Input validation and XSS protection
Use centralized validation in services and controllers to verify:

Required fields
Date ranges
Numeric ranges (rates, occupancy, quantities)
Use the HTML/XSS utility and JSTL functions (c:out, fn:escapeXml) when rendering user-supplied data on JSP pages.

### Authentication & authorization

Controllers enforce role-based access where applicable:
Admin-only actions (e.g., configuration, certain settings).
Reservationist operations for day-to-day booking management.
Ensure session checks are in place and users are redirected to login when necessary.

### Session and error handling

The application includes:
Custom 404 and 500 error pages.
Session timeout handling to protect against stale sessions.
Avoid leaking stack traces or sensitive details in error pages.

### Database and credentials

Store database configuration in db.properties (not committed with real secrets in production).
On production systems:
Use environment variables or externalized configuration for credentials.
Restrict database user permissions to only what is needed.

### Logging and monitoring

Log failed login attempts, validation errors, and unexpected exceptions at an appropriate level.
Avoid logging sensitive data such as passwords or full credit card numbers.

### Dependency management

Dependencies are managed via Maven with explicit versions in pom.xml.
Some libraries are pinned or overridden to address known CVEs (e.g., lz4-java, commons-lang3).
Periodically run dependency checks and update insecure libraries.