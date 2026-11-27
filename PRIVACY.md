# Jelu on TOS privacy policy

The app is operated by the owner of the NAS. Jelu stores account identifiers and password hashes, sign-in activity, library entries and reading history, reviews, and files users upload or import. It uses these records for account access and library management. A NAS administrator may have access to application data and backups. Reviews or library entries can be visible to other instance users through Jelu's sharing features.

The package uses a SQLite database and file directories on the NAS. Jelu does not need an external service to store books entered manually. Online metadata searches can send book titles, author names or ISBNs to configured providers, such as Google Books and Goodreads. Wikipedia lookups send the author name, and adding a cover by URL contacts the specified host. LDAP, proxy authentication and OAuth use the services the administrator configures. When the NAS retrieves the image, Docker Hub receives normal download request metadata such as the NAS's public IP address.

Data is kept until users or the administrator delete it, subject to the NAS backup schedule. Use Jelu's account and library settings to review, correct or remove entries and the export feature to download your library. Contact the NAS administrator for account, sign-in history and backup requests. For package issues, use the [package repository](https://github.com/LuYifei-TOS-Apps/tos-jelu/issues).

Jelu uses account authentication and the package runs the application as a non-root user. Use trusted networks or HTTPS, restrict application-data and backup access, and protect administrator credentials. Avoid including private records in public support requests.
