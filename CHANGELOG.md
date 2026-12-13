# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project
uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed

- A published post that gains or loses a password now invalidates cached
  lists like an unpublish. Before, `post_updated` ignored the change because
  the status stayed `publish`, so a list that excludes protected posts
  (`has_password => false`, as the Recent Posts widget queries) kept showing
  the post's title and excerpt until the entry expired. The hit-time safety
  net also re-checks each ID's password state for queries that set
  `has_password`. (#15)
- PRD case 9 and acceptance test 56 said WordPress never shows a
  `suppress_filters` query to the plugin. It does: `posts_pre_query` still
  runs for it. The PRD now matches the code and README, which already
  exclude such a query explicitly (#3).
- README: the Composer install now works while the Packagist listing is
  pending. It adds the GitHub repository as a `vcs` source with
  `"no-api": true`, so no GitHub token is needed, and gives the steps that
  put the plugin in the site's plugins folder rather than `vendor/`:
  allowing and requiring `composer/installers`, and `installer-paths` when
  `composer.json` is not in the WordPress root (#6).

### Tests

- A `suppress_filters` query is not served from an entry recorded by the
  same query without the flag (#3). The existing test passed even with
  the exclusion removed.

## [0.1.0] - 2026-11-14

### Added

- Caching of ordered post ID lists and found-rows counts for eligible
  secondary `WP_Query` runs, served through `posts_pre_query` to anonymous
  front-end requests only.
- Signatures: `register_signature()`, `unregister_signature()`,
  `get_signatures()`, a default `front-page` signature, named contexts
  (`front_page`, `home`, `archive`, `singular`, `category`, `tag`,
  `author`, `date`, `any`) and the `query_id_cache` query variable for
  opt-in and opt-out.
- Fresh and TTL freshness classes, with `auto` choosing by order.
- Term-scoped invalidation on publish, unpublish, order-relevant updates,
  permanent delete, term assignment, term creation, edit, delete and split, and
  sticky changes, in every context.
- Transient (single blob) and object cache (per entry) stores, chosen
  automatically, replaceable through `query_id_cache_store`.
- WP-CLI commands `status`, `list` and `flush`.
- Optional `X-Query-Id-Cache` debug header, actions for hits, misses,
  writes, invalidations and flushes, and once-per-request failure logging.
- Uninstall cleanup on every site of a network.

[Unreleased]: https://github.com/IndianOpinion/query-id-cache/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/IndianOpinion/query-id-cache/releases/tag/v0.1.0
