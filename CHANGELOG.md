# Changelog

## [8.2.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v8.1.0...tremendous-python-v8.2.0) (2026-12-16)


### Features

* add `failed_at`, `failed_reason` to Topup ([f013871](https://github.com/tremendous-rewards/tremendous-python/commit/f013871346e4ede44dfcb7d8036c6a9290ced6d5))
* add `failed` status to Topup ([f013871](https://github.com/tremendous-rewards/tremendous-python/commit/f013871346e4ede44dfcb7d8036c6a9290ced6d5))


### Documentation

* clarify `role` field requirements for connected org members ([5e41320](https://github.com/tremendous-rewards/tremendous-python/commit/5e41320c8ae94d004c2c2db65ec2632da73634c6))
* update `role` field description for connected org members ([e720ebd](https://github.com/tremendous-rewards/tremendous-python/commit/e720ebd5a25821a52717b8565ede48e3912d48d1))

## [8.1.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v8.0.1...tremendous-python-v8.1.0) (2026-11-25)


### Features

* add `total_count` to list campaigns response ([ee0412d](https://github.com/tremendous-rewards/tremendous-python/commit/ee0412dd945dcd976e99f577892ee9edcabe1392))
* add pagination to list campaigns endpoint ([ee0412d](https://github.com/tremendous-rewards/tremendous-python/commit/ee0412dd945dcd976e99f577892ee9edcabe1392))

## [8.0.1](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v8.0.0...tremendous-python-v8.0.1) (2026-11-25)


### Documentation

* clarify admin deletion restriction on DELETE member ([ab82e26](https://github.com/tremendous-rewards/tremendous-python/commit/ab82e26f4d4759b32b227c8c5c09fca1a86afe8b))

## [8.0.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v7.0.0...tremendous-python-v8.0.0) (2026-11-07)


### ⚠ BREAKING CHANGES

* remove create API key endpoint

### Features

* add `crypto_currency` product category ([5d30195](https://github.com/tremendous-rewards/tremendous-python/commit/5d30195d1a058efc1d5e350721ac3791211e4535))
* add `timezone` to create organization request ([02876f9](https://github.com/tremendous-rewards/tremendous-python/commit/02876f968165f9b3928c43073c84c791c288b740))
* add `timezone` to create report request ([02876f9](https://github.com/tremendous-rewards/tremendous-python/commit/02876f968165f9b3928c43073c84c791c288b740))
* add nullable `timezone` field to Organization ([02876f9](https://github.com/tremendous-rewards/tremendous-python/commit/02876f968165f9b3928c43073c84c791c288b740))


### Bug Fixes

* remove create API key endpoint ([5d30195](https://github.com/tremendous-rewards/tremendous-python/commit/5d30195d1a058efc1d5e350721ac3791211e4535))


### Documentation

* update member docs to reference dashboard ([5d30195](https://github.com/tremendous-rewards/tremendous-python/commit/5d30195d1a058efc1d5e350721ac3791211e4535))

## [7.0.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v6.0.0...tremendous-python-v7.0.0) (2026-10-26)


### ⚠ BREAKING CHANGES

* drop support for Python 3.10 ([#159](https://github.com/tremendous-rewards/tremendous-python/issues/159))

### Features

* add `payment_id` field to balance transactions ([531b695](https://github.com/tremendous-rewards/tremendous-python/commit/531b6952b4813ecb0fe0d0c8e8ed481e542e78df))
* drop support for Python 3.10 ([#159](https://github.com/tremendous-rewards/tremendous-python/issues/159)) ([b08db09](https://github.com/tremendous-rewards/tremendous-python/commit/b08db092a3c10221039e530a3bf8fa866be62dab))


### Bug Fixes

* remove `HRK` currency code ([531b695](https://github.com/tremendous-rewards/tremendous-python/commit/531b6952b4813ecb0fe0d0c8e8ed481e542e78df))


### Documentation

* clarify `external_id` lookup precedence for orders ([531b695](https://github.com/tremendous-rewards/tremendous-python/commit/531b6952b4813ecb0fe0d0c8e8ed481e542e78df))
* document pending card payment behavior for orders ([531b695](https://github.com/tremendous-rewards/tremendous-python/commit/531b6952b4813ecb0fe0d0c8e8ed481e542e78df))
* update `deliver_at` description with timezone details ([531b695](https://github.com/tremendous-rewards/tremendous-python/commit/531b6952b4813ecb0fe0d0c8e8ed481e542e78df))
* update fraud review `reasons` descriptions ([531b695](https://github.com/tremendous-rewards/tremendous-python/commit/531b6952b4813ecb0fe0d0c8e8ed481e542e78df))

## [6.0.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.21.0...tremendous-python-v6.0.0) (2026-10-02)


### ⚠ BREAKING CHANGES

* require pydantic >= 2.11 (bump openapi-generator to 7.25.0) ([#152](https://github.com/tremendous-rewards/tremendous-python/issues/152))

### Features

* add `CAD` to connected org currency support ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))
* add `CampaignBaseProductsInner` model ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))
* add `id` filter param to list products endpoint ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))
* add connected org member/session responses ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))
* add response models for invoices, reports, ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))
* add response models for members, orgs ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))
* add response models for webhooks, topups, ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))
* add structured response models for rewards, ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))


### Bug Fixes

* delete fraud rule now returns `FraudRule200Response` ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))
* remove `DeleteFraudRule200Response` model ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))
* remove `FraudRule400Response`, `FraudRule422Response` ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))
* remove `GenerateRewardLink403Response` model ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))
* remove `InlineObject1` and `InlineObject1Reward` ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))
* remove `ListRewards429Response` model ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))
* remove `OrderWithoutLinkRewardsInner` model ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))
* remove `ResendReward422Response` model ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))
* remove `UpdateFraudRuleList200Response` model ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))
* require pydantic &gt;= 2.11 (bump openapi-generator to 7.25.0) ([#152](https://github.com/tremendous-rewards/tremendous-python/issues/152)) ([5d29470](https://github.com/tremendous-rewards/tremendous-python/commit/5d2947087fc94c2ff761b6f05bf2850ad39d26b4))
* unify error responses to single error model ([0271884](https://github.com/tremendous-rewards/tremendous-python/commit/02718840549dfff581f409910e9c3d22ba270b77))


### Documentation

* update `RELEASING.md` for the automated SDK regeneration ([#154](https://github.com/tremendous-rewards/tremendous-python/issues/154)) ([5da798a](https://github.com/tremendous-rewards/tremendous-python/commit/5da798afbe3016e15c9483d906fde9dca66e3a74))

## [5.21.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.20.0...tremendous-python-v5.21.0) (2026-07-31)


### Features

* add `currency_code` to connected org creation (USD, EUR, GBP) ([64dd88c](https://github.com/tremendous-rewards/tremendous-python/commit/64dd88c118e5c9a829b1fbd69d2178db5b1b3a95))
* add `INVOICE` and `INVOICE_THEN_BALANCE` as ([98a1a1f](https://github.com/tremendous-rewards/tremendous-python/commit/98a1a1f148f667eaa5511b51d13c2e92bce3d5a3))


### Documentation

* trim trailing whitespace in docstrings ([98a1a1f](https://github.com/tremendous-rewards/tremendous-python/commit/98a1a1f148f667eaa5511b51d13c2e92bce3d5a3))

## [5.20.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.19.0...tremendous-python-v5.20.0) (2026-07-23)


### Features

* add `permission` field to create API key endpoint ([eb1ca06](https://github.com/tremendous-rewards/tremendous-python/commit/eb1ca068d904751bcfbf3338267b4f554e876028))
* add delete member endpoint (DELETE /members) ([2bea0ca](https://github.com/tremendous-rewards/tremendous-python/commit/2bea0caaa2b8aaed60ef5e017c49d9b8a6cff1b8))
* add update member endpoint (PATCH /members) ([2bea0ca](https://github.com/tremendous-rewards/tremendous-python/commit/2bea0caaa2b8aaed60ef5e017c49d9b8a6cff1b8))


### Bug Fixes

* tolerate unknown enum values in API responses ([#132](https://github.com/tremendous-rewards/tremendous-python/issues/132)) ([2ab206c](https://github.com/tremendous-rewards/tremendous-python/commit/2ab206c47975cd0c71aa71e0a3652b20fb7f032f))


### Documentation

* clarify cancel reward fails with `422` if redeemed ([2bea0ca](https://github.com/tremendous-rewards/tremendous-python/commit/2bea0caaa2b8aaed60ef5e017c49d9b8a6cff1b8))
* update sandbox balance limit to $100,000 ([2bea0ca](https://github.com/tremendous-rewards/tremendous-python/commit/2bea0caaa2b8aaed60ef5e017c49d9b8a6cff1b8))

## [5.19.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.18.0...tremendous-python-v5.19.0) (2026-07-03)


### Features

* rename `kyb` to `kyb_prefill` in create ([289f798](https://github.com/tremendous-rewards/tremendous-python/commit/289f7983da9af472a20a6776513f1aa82d0b2262))

## [5.18.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.17.0...tremendous-python-v5.18.0) (2026-06-09)


### Features

* add `Apple Private Relay` fraud review reason ([91603e7](https://github.com/tremendous-rewards/tremendous-python/commit/91603e75e809ae494ba0c1c90f62bf50624c63b3))
* add `prefilled_kyb_details` to connected org ([91603e7](https://github.com/tremendous-rewards/tremendous-python/commit/91603e75e809ae494ba0c1c90f62bf50624c63b3))
* add `ReviewVpn` to fraud rule request config ([91603e7](https://github.com/tremendous-rewards/tremendous-python/commit/91603e75e809ae494ba0c1c90f62bf50624c63b3))
* add `skip_apple_private_relay` VPN fraud config ([91603e7](https://github.com/tremendous-rewards/tremendous-python/commit/91603e75e809ae494ba0c1c90f62bf50624c63b3))
* add `wallet` product category ([91603e7](https://github.com/tremendous-rewards/tremendous-python/commit/91603e75e809ae494ba0c1c90f62bf50624c63b3))
* add optional `kyb` to create connected org ([91603e7](https://github.com/tremendous-rewards/tremendous-python/commit/91603e75e809ae494ba0c1c90f62bf50624c63b3))

## [5.17.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.16.0...tremendous-python-v5.17.0) (2026-05-12)


### Features

* add `auto_add_product_rule` to Campaign ([5a5ddc9](https://github.com/tremendous-rewards/tremendous-python/commit/5a5ddc98d34023f884e5e4ae564dfd3635d7de8c))

## [5.16.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.15.0...tremendous-python-v5.16.0) (2026-05-01)


### Features

* add fraud reason `Allowed country` ([e13667b](https://github.com/tremendous-rewards/tremendous-python/commit/e13667b93b152efa90168d2f50ec82c40e95e3f0))
* add fraud reason `Device on a Tremendous fraud list` ([e13667b](https://github.com/tremendous-rewards/tremendous-python/commit/e13667b93b152efa90168d2f50ec82c40e95e3f0))


### Bug Fixes

* make campaign webpage style `message` nullable ([e13667b](https://github.com/tremendous-rewards/tremendous-python/commit/e13667b93b152efa90168d2f50ec82c40e95e3f0))


### Documentation

* update `currency_code` description to note org default ([e13667b](https://github.com/tremendous-rewards/tremendous-python/commit/e13667b93b152efa90168d2f50ec82c40e95e3f0))

## [5.15.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.14.0...tremendous-python-v5.15.0) (2026-04-22)


### Features

* add `external_name`, `external_email`, `role` to connected org ([de375b6](https://github.com/tremendous-rewards/tremendous-python/commit/de375b628f05910f2907b0c275d0180b59f9b9b3))

## [5.14.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.13.0...tremendous-python-v5.14.0) (2026-04-22)


### Features

* add `currency_code` to balance transactions ([939f5be](https://github.com/tremendous-rewards/tremendous-python/commit/939f5be9356b573cb79bde0cb1fe80f1e3a237ff))
* add `currency_code` to order payments and refunds ([939f5be](https://github.com/tremendous-rewards/tremendous-python/commit/939f5be9356b573cb79bde0cb1fe80f1e3a237ff))
* add `currency_code` to funding source meta ([939f5be](https://github.com/tremendous-rewards/tremendous-python/commit/939f5be9356b573cb79bde0cb1fe80f1e3a237ff))
* add `available_amount`, `pending_amount`, `credit_limit_amount` to funding source meta ([939f5be](https://github.com/tremendous-rewards/tremendous-python/commit/939f5be9356b573cb79bde0cb1fe80f1e3a237ff))
* add `currency_code` to organizations ([939f5be](https://github.com/tremendous-rewards/tremendous-python/commit/939f5be9356b573cb79bde0cb1fe80f1e3a237ff))
* add `currency_code` to create organization request ([939f5be](https://github.com/tremendous-rewards/tremendous-python/commit/939f5be9356b573cb79bde0cb1fe80f1e3a237ff))
* add `fee_charged_to` field to campaigns ([939f5be](https://github.com/tremendous-rewards/tremendous-python/commit/939f5be9356b573cb79bde0cb1fe80f1e3a237ff))
* add `currency_code` to topups ([939f5be](https://github.com/tremendous-rewards/tremendous-python/commit/939f5be9356b573cb79bde0cb1fe80f1e3a237ff))
* add `instant_credit_amount`, `settled_amount`, `expected_settlement_at` to topups ([939f5be](https://github.com/tremendous-rewards/tremendous-python/commit/939f5be9356b573cb79bde0cb1fe80f1e3a237ff))
* add `partially_credited` topup status ([939f5be](https://github.com/tremendous-rewards/tremendous-python/commit/939f5be9356b573cb79bde0cb1fe80f1e3a237ff))
* add `currency_code` to fraud review related rewards ([939f5be](https://github.com/tremendous-rewards/tremendous-python/commit/939f5be9356b573cb79bde0cb1fe80f1e3a237ff))


### Bug Fixes

* make recipient `name` field nullable ([939f5be](https://github.com/tremendous-rewards/tremendous-python/commit/939f5be9356b573cb79bde0cb1fe80f1e3a237ff))
## [5.13.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.12.0...tremendous-python-v5.13.0) (2026-04-17)


### Features

* add `currency_code` field to invoices ([cd80e6c](https://github.com/tremendous-rewards/tremendous-python/commit/cd80e6cc6c3b678d3a595231797eb41fdaf1b8fe))


### Bug Fixes

* deprecate `currency` in favor of `currency_code` ([cd80e6c](https://github.com/tremendous-rewards/tremendous-python/commit/cd80e6cc6c3b678d3a595231797eb41fdaf1b8fe))

## [5.12.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.11.0...tremendous-python-v5.12.0) (2026-04-16)


### Features

* add `currency_code` field to invoice creation ([070b04b](https://github.com/tremendous-rewards/tremendous-python/commit/070b04b9c4edf2b5345e342cfdf23c116820ced2))
* add enum validation for `currency_code` (USD, EUR, GBP) ([070b04b](https://github.com/tremendous-rewards/tremendous-python/commit/070b04b9c4edf2b5345e342cfdf23c116820ced2))


### Bug Fixes

* deprecate `currency` in favor of `currency_code` ([070b04b](https://github.com/tremendous-rewards/tremendous-python/commit/070b04b9c4edf2b5345e342cfdf23c116820ced2))
* remove default `USD` value from `currency` field ([070b04b](https://github.com/tremendous-rewards/tremendous-python/commit/070b04b9c4edf2b5345e342cfdf23c116820ced2))

## [5.11.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.10.1...tremendous-python-v5.11.0) (2026-04-15)


### Features

* add delete connected organization endpoint ([52e3a6f](https://github.com/tremendous-rewards/tremendous-python/commit/52e3a6fbd6858c1eccb30a417187b735078a2d8b))
* add delete connected organization member endpoint ([52e3a6f](https://github.com/tremendous-rewards/tremendous-python/commit/52e3a6fbd6858c1eccb30a417187b735078a2d8b))

## [5.10.1](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.10.0...tremendous-python-v5.10.1) (2026-04-14)


### Bug Fixes

* remove obsolete currency codes `EEK`, `LTL`, `LVL`, `ZMK` ([f0f62c7](https://github.com/tremendous-rewards/tremendous-python/commit/f0f62c7c27883e95c01f1a760f225897c9696f35))
* replace `BYR` with `BYN` in currency codes ([f0f62c7](https://github.com/tremendous-rewards/tremendous-python/commit/f0f62c7c27883e95c01f1a760f225897c9696f35))

## [5.10.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.9.0...tremendous-python-v5.10.0) (2026-03-20)


### Features

* add `PENDING SETTLEMENT` to order `status` enum ([cae7e06](https://github.com/tremendous-rewards/tremendous-python/commit/cae7e063448867b20ef54b19a0e9324b23799fc9))

## [5.9.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.8.0...tremendous-python-v5.9.0) (2026-03-19)


### Features

* add `international_bank` product category ([ccc2fbe](https://github.com/tremendous-rewards/tremendous-python/commit/ccc2fbe17c375bcc7250769af82cc8192466f387))

## [5.8.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.7.0...tremendous-python-v5.8.0) (2026-02-27)


### Features

* rename order `status` enum value `CART` to `OPEN` ([389b231](https://github.com/tremendous-rewards/tremendous-python/commit/389b2314f919b43e756e64e6c9fb95243f5fd8b7))

## [5.7.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.6.0...tremendous-python-v5.7.0) (2026-02-25)


### Features

* add nullable `expires_at` field to Reward responses across all ([9f1b2d8](https://github.com/tremendous-rewards/tremendous-python/commit/9f1b2d80f24bffdf262bef525fc6c4283480372a))


### Bug Fixes

* Remove `BGN` currency code reference ([9f1b2d8](https://github.com/tremendous-rewards/tremendous-python/commit/9f1b2d80f24bffdf262bef525fc6c4283480372a))

## [5.6.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.5.0...tremendous-python-v5.6.0) (2026-02-07)


### Features

* add create field endpoint (POST /fields) ([972b8d9](https://github.com/tremendous-rewards/tremendous-python/commit/972b8d950be83abf0a4aa164e2a274437b5d5d03))
* regenerate SDK ([#70](https://github.com/tremendous-rewards/tremendous-python/issues/70)) ([972b8d9](https://github.com/tremendous-rewards/tremendous-python/commit/972b8d950be83abf0a4aa164e2a274437b5d5d03))


### Bug Fixes

* type field data as structured object instead of untyped dict ([972b8d9](https://github.com/tremendous-rewards/tremendous-python/commit/972b8d950be83abf0a4aa164e2a274437b5d5d03))

## [5.5.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.4.0...tremendous-python-v5.5.0) (2026-01-28)


### Features

* add currency support to invoices (USD, EUR, GBP) ([d0bfb27](https://github.com/tremendous-rewards/tremendous-python/commit/d0bfb27297560ea01fcbbbd72de5d727088c8f7f))
* add new Topups API (create, get, list) ([d0bfb27](https://github.com/tremendous-rewards/tremendous-python/commit/d0bfb27297560ea01fcbbbd72de5d727088c8f7f))
* allow BALANCE keyword in get_funding_source ([d0bfb27](https://github.com/tremendous-rewards/tremendous-python/commit/d0bfb27297560ea01fcbbbd72de5d727088c8f7f))
* expand fraud review schema with additional fields ([d0bfb27](https://github.com/tremendous-rewards/tremendous-python/commit/d0bfb27297560ea01fcbbbd72de5d727088c8f7f))
* regenerate SDK ([#67](https://github.com/tremendous-rewards/tremendous-python/issues/67)) ([d0bfb27](https://github.com/tremendous-rewards/tremendous-python/commit/d0bfb27297560ea01fcbbbd72de5d727088c8f7f))


### Bug Fixes

* make funding source meta fields nullable ([d0bfb27](https://github.com/tremendous-rewards/tremendous-python/commit/d0bfb27297560ea01fcbbbd72de5d727088c8f7f))
* update redemption method enum values ([d0bfb27](https://github.com/tremendous-rewards/tremendous-python/commit/d0bfb27297560ea01fcbbbd72de5d727088c8f7f))

## [5.4.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.3.0...tremendous-python-v5.4.0) (2025-10-21)


### Features

* add `subcategory` enum to Products ([532da8d](https://github.com/tremendous-rewards/tremendous-python/commit/532da8db4bfb151931f695a0bb7cb6a4dac7e19e))
* enforce a 50000 limit for the IP/email list on custom fraud rules ([532da8d](https://github.com/tremendous-rewards/tremendous-python/commit/532da8db4bfb151931f695a0bb7cb6a4dac7e19e))
* regen SDK ([#64](https://github.com/tremendous-rewards/tremendous-python/issues/64)) ([532da8d](https://github.com/tremendous-rewards/tremendous-python/commit/532da8db4bfb151931f695a0bb7cb6a4dac7e19e))
* remove `pending_confirmation` status from Funding Sources ([532da8d](https://github.com/tremendous-rewards/tremendous-python/commit/532da8db4bfb151931f695a0bb7cb6a4dac7e19e))

## [5.3.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.2.0...tremendous-python-v5.3.0) (2025-08-07)


### Features

* add address fields to funding sources meta schema ([ad6e0b5](https://github.com/tremendous-rewards/tremendous-python/commit/ad6e0b5e3732d7c12b4ec117a9020cac5e932f78))
* add Cash App as product category ([ad6e0b5](https://github.com/tremendous-rewards/tremendous-python/commit/ad6e0b5e3732d7c12b4ec117a9020cac5e932f78))
* regenerate SDK ([#59](https://github.com/tremendous-rewards/tremendous-python/issues/59)) ([ad6e0b5](https://github.com/tremendous-rewards/tremendous-python/commit/ad6e0b5e3732d7c12b4ec117a9020cac5e932f78))


### Documentation

* clarify resend reward API restrictions ([ad6e0b5](https://github.com/tremendous-rewards/tremendous-python/commit/ad6e0b5e3732d7c12b4ec117a9020cac5e932f78))

## [5.2.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.1.0...tremendous-python-v5.2.0) (2025-07-28)


### Features

* add credit_limit_cents to funding source for commercial invoicing ([e41dc35](https://github.com/tremendous-rewards/tremendous-python/commit/e41dc359cbcad24d86a84f952349ebeb2e1f201e))
* include invoice data in funding sources schema ([e41dc35](https://github.com/tremendous-rewards/tremendous-python/commit/e41dc359cbcad24d86a84f952349ebeb2e1f201e))
* regenerate SDK ([#57](https://github.com/tremendous-rewards/tremendous-python/issues/57)) ([e41dc35](https://github.com/tremendous-rewards/tremendous-python/commit/e41dc359cbcad24d86a84f952349ebeb2e1f201e))
* update limit param in List rewards ([e41dc35](https://github.com/tremendous-rewards/tremendous-python/commit/e41dc359cbcad24d86a84f952349ebeb2e1f201e)), closes [#55](https://github.com/tremendous-rewards/tremendous-python/issues/55)


### Bug Fixes

* update amount_money to amount in topup api ([e41dc35](https://github.com/tremendous-rewards/tremendous-python/commit/e41dc359cbcad24d86a84f952349ebeb2e1f201e))

## [5.1.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v5.0.0...tremendous-python-v5.1.0) (2025-06-24)


### Bug Fixes

* unlock `urllib3` dependency to support recent releases ([#53](https://github.com/tremendous-rewards/tremendous-python/issues/53)) ([35c2826](https://github.com/tremendous-rewards/tremendous-python/commit/35c2826006d948cc8105527002ae945bd2ea054d))


### Miscellaneous Chores

* release 5.1.0 ([65f0167](https://github.com/tremendous-rewards/tremendous-python/commit/65f0167caf14bcb8e1e7b1fd65b0c5b95263b170))

## [5.0.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v4.3.0...tremendous-python-v5.0.0) (2025-06-09)


### ⚠ BREAKING CHANGES

* Remove Python 3.7 support ([#50](https://github.com/tremendous-rewards/tremendous-python/issues/50))

### Features

* add more fields to the Funding Source resource ([d6b5213](https://github.com/tremendous-rewards/tremendous-python/commit/d6b5213fe089214deb7d75c570392ae68c34278e))
* add support for the Cancel Reward endpoint ([d6b5213](https://github.com/tremendous-rewards/tremendous-python/commit/d6b5213fe089214deb7d75c570392ae68c34278e))
* add support for the Connected Organization and Connected ([d6b5213](https://github.com/tremendous-rewards/tremendous-python/commit/d6b5213fe089214deb7d75c570392ae68c34278e))
* regen SDK code ([#52](https://github.com/tremendous-rewards/tremendous-python/issues/52)) ([d6b5213](https://github.com/tremendous-rewards/tremendous-python/commit/d6b5213fe089214deb7d75c570392ae68c34278e))
* update fields regarding disclosures on the Products resource ([d6b5213](https://github.com/tremendous-rewards/tremendous-python/commit/d6b5213fe089214deb7d75c570392ae68c34278e))


### Bug Fixes

* expect `200` instead of `201` when creating a Report or a Campaign ([d6b5213](https://github.com/tremendous-rewards/tremendous-python/commit/d6b5213fe089214deb7d75c570392ae68c34278e))
* Remove Python 3.7 support ([#50](https://github.com/tremendous-rewards/tremendous-python/issues/50)) ([17d8d5c](https://github.com/tremendous-rewards/tremendous-python/commit/17d8d5ca06983edab63c5736814ff1c46dc15be0))

## [4.3.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v4.2.0...tremendous-python-v4.3.0) (2024-12-03)


### Features

* add `DeliveryMetadata` to `POST /orders` ([#42](https://github.com/tremendous-rewards/tremendous-python/issues/42)) ([d625a11](https://github.com/tremendous-rewards/tremendous-python/commit/d625a113e08d600e4d1c3d6d1a6af67f68708dbc))


### Bug Fixes

* add missing `FraudReviewReason` value ([d625a11](https://github.com/tremendous-rewards/tremendous-python/commit/d625a113e08d600e4d1c3d6d1a6af67f68708dbc))
* fix typos ([d625a11](https://github.com/tremendous-rewards/tremendous-python/commit/d625a113e08d600e4d1c3d6d1a6af67f68708dbc))

## [4.2.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v4.1.0...tremendous-python-v4.2.0) (2024-11-08)


### Features

* add `discount` to `Order` payment details ([4158c9e](https://github.com/tremendous-rewards/tremendous-python/commit/4158c9e5bbf86e0443bd02ca6f3971af76cedde9))
* add `risk` property to fraud reviews ([4158c9e](https://github.com/tremendous-rewards/tremendous-python/commit/4158c9e5bbf86e0443bd02ca6f3971af76cedde9))
* include order property when possible on balance transactions endpoint ([#35](https://github.com/tremendous-rewards/tremendous-python/issues/35)) ([4158c9e](https://github.com/tremendous-rewards/tremendous-python/commit/4158c9e5bbf86e0443bd02ca6f3971af76cedde9))


### Bug Fixes

* fix `POST /orders` "created" response schema ([#38](https://github.com/tremendous-rewards/tremendous-python/issues/38)) ([df2f204](https://github.com/tremendous-rewards/tremendous-python/commit/df2f204330a47d9968cd8a731eadf99e8c263130))

## [4.1.0](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v4.0.1...tremendous-python-v4.1.0) (2024-11-04)


### Features

* add /reports endpoints ([#32](https://github.com/tremendous-rewards/tremendous-python/commit/a8419dddbbaa872fab7a556a47aec0672b4fdb3b))
* add support for updated_phone and updated_email on POST /api/v2/reward/:id/resend ([#32](https://github.com/tremendous-rewards/tremendous-python/commit/a8419dddbbaa872fab7a556a47aec0672b4fdb3b))

## [4.0.1](https://github.com/tremendous-rewards/tremendous-python/compare/tremendous-python-v4.0.0...tremendous-python-v4.0.1) (2024-09-26)


### Bug Fixes

* fix `User-Agent` interpolation ([b8f5637](https://github.com/tremendous-rewards/tremendous-python/commit/b8f56375c51d48ea5636535e585937f244df1bbb))
* regenerate internal classes after spec cleanup ([da9d188](https://github.com/tremendous-rewards/tremendous-python/commit/da9d188f12df022cf245babfd323b00ff4591cbc))
