Welcome to the Wordfence to Cloudflare Plugin Wiki!

Enhance your WordPress website's security by seamlessly integrating Wordfence with Cloudflare. The Wordfence to Cloudflare plugin automates the synchronization of blocked IPs from Wordfence to Cloudflare's firewall, providing an additional layer of protection against malicious traffic.

Table of Contents
[Introduction](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#introduction)
[Features](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#features)
[Free Features](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#free-features)
[Premium Features](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#premium-features)
[Installation](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#installation)
[Configuration](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#configuration)
[Cloudflare Settings](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#cloudflare-settings)
[Wordfence Settings](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#wordfence-settings)
[AbuseIPDB Integration](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#abuseipdb-integration)
[WhatIsMyBrowser.com Integration](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#whatismybrowsercom-integration-premium)
[Usage](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#usage)
[Automatic IP Synchronization](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#automatic-ip-synchronization)
[Manual Synchronization](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#manual-synchronization)
[Captured Traffic Data](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#captured-traffic-data-premium)
[Advanced Settings](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#advanced-settings)
[Frequently Asked Questions](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#frequently-asked-questions)
[Support and Contribution](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#support-and-contribution)
[License](https://github.com/itcssec/Wordfence2Cloudflare/wiki/_new#license)

Introduction
Welcome to the Wordfence to Cloudflare plugin! This powerful tool enhances your website's security by combining the strengths of Wordfence and Cloudflare. By automatically synchronizing blocked IPs from Wordfence to Cloudflare's firewall, you can stop malicious traffic before it reaches your server, reducing load and enhancing performance.

Features
Free Features
Automatic IP Synchronization
Effortlessly sync blocked IPs from Wordfence to Cloudflare's firewall.

Customizable Settings
Tailor the plugin to your needs with adjustable settings:

Blocked Hits Threshold
Block Scope (Domain or Account)
Block Mode (e.g., Block, Managed Challenge)
Cron Interval
Manual Synchronization
Trigger synchronization manually when immediate action is needed.

AbuseIPDB Integration
Optional integration to fetch detailed information about blocked IPs:

Country Code
Usage Type
ISP Information
Confidence Score
Premium Features
Captured Traffic Data
Log and analyze incoming traffic for enhanced security insights.

Exclude User Roles
Exclude specific WordPress user roles from traffic logging.

WhatIsMyBrowser.com API Integration
Advanced user agent analysis and detection capabilities.

Enhanced AbuseIPDB Integration
Automatic updates for all entries with the same IP address.

Priority Support
Access dedicated support for assistance and troubleshooting.

Installation
Download the Plugin

Clone the repository or [download the latest release](https://github.com/itcssec/Wordfence2Cloudflare/releases).
Upload to WordPress

Upload the wordfence-to-cloudflare directory to /wp-content/plugins/.
Activate the Plugin

In your WordPress dashboard, navigate to Plugins and activate Wordfence to Cloudflare.
Configuration
Cloudflare Settings
Obtain Cloudflare Credentials

Email: Your Cloudflare account email.
API Key: Your Global API Key or an API Token with necessary permissions.
Zone ID: Found in your Cloudflare dashboard under the domain's overview.
Account ID: Located in your Cloudflare profile settings.
Configure Plugin Settings

Navigate to Settings > WTC Settings.
Enter your Cloudflare credentials securely.
Adjust settings like Blocked Hits Threshold, Block Scope, and Block Mode.

Wordfence Settings
Ensure Wordfence is installed and actively blocking malicious IPs.
AbuseIPDB Integration
Sign Up for [AbuseIPDB](https://www.abuseipdb.com/)

Visit AbuseIPDB and sign up for an API key.
Enable Integration

In the plugin settings, enter your AbuseIPDB API key.
Enable the AbuseIPDB Lookup option.

WhatIsMyBrowser.com Integration (Premium)
Obtain API Key

Register at WhatIsMyBrowser.com for an API key.
Configure Integration

Enter the API key in the plugin's settings under WhatIsMyBrowser API Key.
Enable the integration features as desired.
Usage
Automatic IP Synchronization
The plugin automatically syncs blocked IPs based on your configured cron interval.
IPs exceeding the Blocked Hits Threshold are added to Cloudflare's firewall.
Manual Synchronization
Navigate to Settings > WTC Settings.
Click the Run Process button to trigger synchronization immediately.

Captured Traffic Data (Premium)
Access detailed logs under the Captured Traffic Data tab.
Analyze user agents, request methods, and more.
Exclude specific user roles from logging in the settings.

Advanced Settings
Blocked Hits Threshold: Define the minimum number of blocked hits before an IP is synchronized.
Block Scope: Choose between domain-specific or account-wide blocking.
Block Mode: Select the action for Cloudflare to take (e.g., Block, Challenge).
Cron Interval: Set how frequently the plugin checks for new blocked IPs.
Frequently Asked Questions
How do I obtain my Cloudflare Zone ID and Account ID?
Zone ID: Log into Cloudflare, select your domain, and find the Zone ID on the Overview page.
Account ID: Click on your profile in Cloudflare; the Account ID is listed there.
Can I use an API Token instead of the Global API Key?
Yes, ensure the API Token has the necessary permissions for firewall access.
Is the plugin compatible with IPv6 addresses?
Absolutely, the plugin supports both IPv4 and IPv6 addresses.
How does the plugin handle my API keys?
All API keys are securely stored using WordPress's options API and are never exposed in plain text.
Support and Contribution
Support: For assistance, please open an issue on our [GitHub Issues](https://github.com/itcssec/Wordfence2Cloudflare/issues) page or contact us at info@itcs.services.

License
This project is licensed under the [GNU GENERAL PUBLIC LICENSE](https://github.com/itcssec/Wordfence2Cloudflare?tab=GPL-3.0-1-ov-file#readme).

Thank you for using Wordfence to Cloudflare! 