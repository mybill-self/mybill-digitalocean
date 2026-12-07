# DigitalOcean for MyBill

DigitalOcean Droplets through the DigitalOcean API: list, power, rebuild and reverse DNS.

This is the official DigitalOcean infrastructure provider for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- DigitalOcean website: https://www.digitalocean.com

## Server types

DigitalOcean supports VPS through MyBill.

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **DigitalOcean** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the DigitalOcean credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Personal Access Token | password | Yes |

- **Personal Access Token** — Control panel → API → Tokens. Needs droplet read and update. Stored encrypted.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-digitalocean/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
