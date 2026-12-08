# MageSuite_UrlRewriteMassActions

## Overview

- Module: `MageSuite_UrlRewriteMassActions`
- Namespace: `MageSuite\UrlRewriteMassActions`
- Package: `creativestyle/magesuite-url-rewrite-mass-actions`
- GitLab repo: `magesuite/url-rewrite-mass-actions`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_UrlRewrite`: the URL rewrite grid and `UrlPersistInterface`

## Summary

Was meant to add a "Delete" mass action to the admin URL rewrite grid (Marketing > SEO & Search > URL Rewrites), deleting the selected rewrites through `Magento\UrlRewrite\Model\UrlPersistInterface`. On Magento 2.4 the grid it extends no longer exists, so the mass action is not shown; Magento's own `url_rewrite_listing` UI component already has a mass delete.

## Features

### 1. Mass delete of URL rewrites

- Entry: `view/adminhtml/layout/adminhtml_url_rewrite_index.xml` adds a `Magento\Backend\Block\Widget\Grid\Massaction` to block `adminhtml.block.url_rewrite.grid`; action `url_rewrite_mass_actions/rewrite/delete` (`etc/adminhtml/routes.xml`) -> `Controller/Adminhtml/Rewrite/Delete.php`
- Logic:
  - reads `url_rewrite_ids` (array), calls `deleteByData(['url_rewrite_id' => $ids])`, redirects to the referer
- Gotchas:
  - block `adminhtml.block.url_rewrite.grid` is not defined anywhere in this Magento version (`Magento_UrlRewrite` renders `url_rewrite_listing`), so the layout reference is silently ignored and the mass action never appears
  - the controller is still reachable by URL: it implements no `Http*ActionInterface` (any HTTP method) and keeps the default `ADMIN_RESOURCE` `Magento_Backend::admin`, so any admin user can delete rewrites regardless of the `Magento_UrlRewrite::urlrewrite` permission

## Dead code

- The whole module on Magento 2.4.x: the layout extends a removed grid block, and no other caller of the controller was found (checked PHP, XML, PHTML, JS in `vendor/creativestyle` and `app/code`)

## Known inaccuracies

- the mass action option key is `export` although it deletes
- `README.md` contains only a Confluence link

## Tests

- none
