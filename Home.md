Welcome to the "LogScale Package for Nextcloud" wiki.

The high-level steps required to make use of the Falcon LogScale Nextcloud Package
1. [Configure Nextcloud](https://github.com/bgraabek/LogScale-Package-for-Nextcloud/wiki/Configure-your-Nextcloud-server) to write events to nextcloud.log and audit.log log files
2. [Set up Falcon LogScale](https://github.com/bgraabek/LogScale-Package-for-Nextcloud/wiki/Setting-up-Falcon-LogScale)
 * Create a repository for Nextcloud data (unless you already have one)
 * Install the Nextcloud package within that repository
 * Get the default ingest token for that repository
3. [Install and configure Falcon LogScale collector](https://github.com/bgraabek/LogScale-Package-for-Nextcloud/wiki/Install-and-configure-Falcon-LogScale-Collector). In the LogScale collector config.yaml file define:
 * log file path
 * ingest token
 * Falcon LogScale URL