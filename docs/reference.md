# DigitalOcean integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: infrastructure provider
- Slug: `digitalocean`
- Class: `Modules\Providers\Digitalocean\DigitaloceanProvider`
- Installed path: `modules/providers/digitalocean/DigitaloceanProvider.php`

## Settings

- `api_token` (password), required — Personal Access Token. Control panel → API → Tokens. Needs droplet read and update. Stored encrypted.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
