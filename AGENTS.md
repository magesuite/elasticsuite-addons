# MageSuite_ElasticSuiteAddons

## Overview

- Module: `MageSuite_ElasticSuiteAddons`
- Namespace: `MageSuite\ElasticSuiteAddons`
- Package: `creativestyle/magesuite-elasticsuite-addons`
- GitLab repo: `magesuite/elasticsuite-addons`
- Project: reusable MageSuite module
- Depends on:
  - `Smile_ElasticsuiteCatalog` (only declared sequence): layered navigation slider, fulltext indexer datasource
  - `Smile_ElasticsuiteCore`, `Smile_ElasticsuiteThesaurus`, `Smile_ElasticsuiteVirtualCategory`, `Smile_ElasticsuiteCatalogRule`, `Smile_ElasticsuiteCatalogOptimizer`, `Smile_ElasticsuiteIndices` (not declared): plugin targets and DI arguments
  - `MageSuite_Autocomplete` (composer, not declared): `Helper\Configuration::isGenerationEnabled()` plugin
  - theme-creativeshop: renders `slider_display_mode`, `display_searchbox` and the filter view model, reads `maxItemsCount` in `Smile_ElasticsuiteCatalog/web/js/range-slider-widget-ext.js`
- Admin config: Catalog > Catalog > Catalog Filters (`catalog/catalog_filters`); ElasticSuite tab: Catalog Search (`smile_elasticsuite_catalogsearch_settings/catalogsearch`), Miscellaneous (`smile_elasticsuite_misc_settings/routing_settings`, `ghost_indices`); MageSuite tab: `smile_elasticsuite_optimization_configuration`
- ACL: `MageSuite_ElasticSuiteAddons::config_smile_elasticsuite_optimization_configuration`
- Config readers: `Helper/Configuration.php`, `Helper/Configuration/LayeredNavigation.php`, `Helper/SearchOptimizationConfiguration.php`

## Summary

Collection of ElasticSuite extensions for MageSuite shops: injects autocomplete phrases into quick search queries with few or no results, simplifies long search queries (no thesaurus, expansion or term generation, a lighter multi-match query), and disables ElasticSuite's virtual category router by default. Layered navigation gets per-attribute slider display mode and search box options, hiding of filters with too few options, a product count for range sliders and optional indexing of the lowest child value of decimal attributes. It also removes ghost indices by cron and CLI (`es:remove_ghosts`), adds an "Only new products" rule condition, adds product cache tags of all search hits on category pages and removes the ElasticSuite footer link.

## Features

### 1. Suggested phrase injection in quick search

- Entry: `Plugin/Smile/ElasticsuiteCore/Search/Request/Builder/InjectSuggestedTermsAsSearchPhrase.php`, around `Smile\ElasticsuiteCore\Search\Request\Builder::create()`, global, no sortOrder
- Config: `smile_elasticsuite_catalogsearch_settings/catalogsearch/always_inject_suggested_phrases` (default `0`), `inject_suggested_phrases_when_no_results_are_found` (`1`), `maximum_amount_of_products_that_trigger_phrase_injection` (`10`)
- Logic:
  - only `quick_search_container` with a query; the query is replaced by the titles of `Smile\ElasticsuiteCore\Model\Autocomplete\Terms\DataProvider` items
  - injects when "always" is on, or the request is spellchecked and the no-results option is on, or the original query has <= the max products
- Gotchas:
  - the original count comes from an extra unfiltered search (`from 0, size 0`), cached per query text; it must stay unfiltered, otherwise layered navigation counts and the grid disagree (MU-455)
  - the max-products rule applies even with both flags off; set it to `0` to disable injection by count

### 2. Long query optimisation (P2G-2105, MGS-5882)

- Why: search page performance; very long queries made thesaurus and expansion searches slow
- Entry: `Plugin/ElasticsuiteThesaurus/RewriteQueryIfSearchQueryTextIsTooLong.php` (after `Smile\ElasticsuiteCore\Search\Request\Query\Fulltext\QueryBuilder::create()`, sortOrder 10); `Plugin/ElasticsuiteThesaurus/Config/DisableSynonymSearchForLongQueryText.php` (10) and `DisableExpansionSearchForLongQueryText.php` (20) around `ThesaurusConfig`; `Plugin/Autocomplete/Helper/Configuration/DisableGenerationOfTermsForLongQueryText.php` around `MageSuite\Autocomplete\Helper\Configuration::isGenerationEnabled()`; all global `etc/di.xml`
- Config: `smile_elasticsuite_optimization_configuration/general/is_enabled` (default `0`), `query_words_limit` (`5`), `minimum_should_match` (`75`), `skip_short_numerical_terms` (`1`), `minimum_numerical_terms_lenght` (`5`), `tie_breaker` (`0.1`), `cut_off_frequency` (`0.15`)
- Logic:
  - "long" = more words in request param `q` than the limit (`Helper/QueryTextHelper.php`, Unicode letters, digits-only tokens not counted)
  - a long query's `Filtered` query is replaced by a multi-match without fuzziness, with special chars removed and short numeric terms dropped (`Service/RewriteQuery.php`)
- Gotchas:
  - `etc/di.xml` also re-declares Smile's `queryRewriteSynonyms` plugin with sortOrder 10 so both run in a defined order
  - the word count reads the HTTP request, not the query text passed to the builder, so it has no effect outside a request with `q`

### 3. Virtual category router switch (KRG-2262)

- Why: Smile's router matched partial category URLs, e.g. a second store code in the path, giving duplicate content
- Entry: `Plugin/Smile/ElasticsuiteVirtualCategory/Controller/Router/DisableElasticSearchVirtualCategoryRouter.php`, around `match()`, global, no sortOrder
- Config: `smile_elasticsuite_misc_settings/routing_settings/enable_virtual_category_router`, default `0` (router off)

### 4. Layered navigation attribute options (P2G-1432)

- Entry: `Plugin/Catalog/Block/Adminhtml/Product/Attribute/Edit/Tab/Front/SliderDisplayMode.php` (sortOrder 150) and `DisplaySearchbox.php` (160), around `setForm()`, `etc/adminhtml/di.xml`
- Entry: `ViewModel/Layer/DisplayFiltersConfiguration.php`, set as `view_model` in theme-creativeshop layouts (`catalog_category_view_type_layered.xml`, `catalogsearch_result_index.xml`, brand page)
- Config: `catalog/catalog_filters/min_options_qty`, default `0` (all filters shown)
- DB: `catalog_eav_attribute.slider_display_mode` (`inputs-with-slider` / `inputs-only` / `slider-only`), `catalog_eav_attribute.display_searchbox`, added by legacy `Setup/UpgradeSchema.php`
- Gotchas: the slider field is shown only for decimal attributes or attributes with frontend class `validate-number`; only theme-creativeshop templates read the columns

### 5. Range slider counts (MU-36, MGS-5690)

- Entry: `Plugin/Smile/ElasticsuiteCatalog/Block/Navigation/Renderer/Slider/ReduceSliderCountByOptions.php`, after `getJsonConfig()`, global, sortOrder 10: adds `maxItemsCount` = layer product collection size; the theme JS shows it while the full range is selected
- Entry: `Plugin/Smile/ElasticsuiteCatalog/Model/Product/Indexer/Fulltext/Datasource/AttributeData/IndexLowestChildValueOfDecimalAttributes.php`, after `addData()`, sortOrder 10, using `Model/Indexer/LowestChildValueOfDecimalAttributes.php`
- Config: `catalog/catalog_filters/index_lowest_child_value_of_decimal_attributes`, default `0`
- Logic:
  - attributes: filterable (or filterable in search) decimal, or varchar with `validate-number`, except `price` (`Model/ResourceModel/DecimalFilterableAttribute.php`)
  - a parent with `children_ids` gets only the minimum of its children's values, like price; values are read from each attribute's backend table
- Gotchas: needs a full `catalogsearch_fulltext` reindex after switching; a configurable then matches a range only by its lowest child value

### 6. Ghost index cleanup (MGS-4109, RK-1145, TOYS-1303)

- Entry: `Cron/RemoveGhostIndices.php` (`etc/crontab.xml`, group `default`), `Console/Command/RemoveGhostIndices.php` (`es:remove_ghosts`, via factory), both call `Service/GhostBuster.php`
- Config: `smile_elasticsuite_misc_settings/ghost_indices/cleanup_schedule`, default `30 17 * * *` (configurable because test environments are off at night)
- Logic: deletes every ElasticSuite index whose status from `Smile\ElasticsuiteIndices\Model\IndexStatsProvider` is ghost

### 7. Smaller additions

- `Rule/Condition/Product/SpecialAttribute/IsNew.php`: "Only new products" condition for virtual categories and optimizers (`news_from_date` / `news_to_date` range), registered in `SpecialAttributesProvider` (`etc/di.xml`)
- `etc/di.xml` adds `int` backend type to the search optimizer attribute list
- `Plugin/Framework/Search/SearchEngine/AddAllDocIdsToCacheTags.php` (after `SearchEngineInterface::search()`, global, no sortOrder): on `catalog_category_view` adds `cat_p_<id>` tags of all hits through block `Block/Cache/Identity.php`, so full page cache is purged even for products hidden by stale indexes
- `view/frontend/layout/default.xml` removes the `elasticsuite_footer` block (MGP-491)

## Known inaccuracies

- `etc/module.xml` sequences only `Smile_ElasticsuiteCatalog`; Core, Thesaurus, VirtualCategory, CatalogRule, CatalogOptimizer, Indices and `MageSuite_Autocomplete` are missing
- `etc/acl.xml` declares `MageSuite_ElasticSuiteAddons::config_catalog_filters`, which no section uses since P2G-1842
- `etc/changelog.xml` cites P2G-1202 (webpage test baseline) for the long query feature, which was done in P2G-2105; versions 1.5.2 and 1.5.4 carry the same date
- `maximum_amount_of_products_that_trigger_phrase_injection` is a text field with a Yes/No source model
- schema changes live in legacy `Setup/UpgradeSchema.php` instead of `db_schema.xml`

## Tests

- `Test/Integration/`: admin attribute form fields, long query config plugins and query rewrite, lowest child value indexing (incl. Adobe Commerce link field), suggested phrase injection
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-elasticsuite-addons/Test/Integration/` (run as in `mgs-cli`, needs the search engine)
- Not covered: ghost index cleanup, virtual category router switch, cache tags plugin, slider `maxItemsCount`, `IsNew` condition
