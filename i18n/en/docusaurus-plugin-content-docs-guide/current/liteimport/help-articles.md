---
id: help-articles
title: Help articles
description: "Manage the FAQs, guides and content pages your customers see from the Liteimport dashboard: which articles the platform provides, how to make your own version, and how to go back."
sidebar_position: 12
---

# Help articles

The FAQs, guides and content pages your customers see in the storefront and mini-apps are
managed in the dashboard under **Content → Help Articles**. The platform provides a set of
articles. You can use them as they are, make your own version of any of them, or add new ones.

## Use your own version

Click the pencil icon next to a platform article, change it and save. This creates your
company's own version. The platform's article is not affected, and other companies don't see
your changes.

- **It replaces the whole article**: your customers see only your version. If the platform
  updates the article later, your version does not change.
- **It has one language**: you write the content in your company's default language, and
  customers who use another language see that same text, untranslated. You can't edit until a
  default language is set: choose one in **Settings → Company → Company Information → Default
  Language**.
- **Deactivating it hides the article**: customers don't see the article at all. The platform's
  version is not shown instead.
- **To go back to the platform's version**, click the trash icon to delete yours.

<Staging source="liteimport#271">

## Where an article comes from

The help article list and editor are now also available in Chinese and Thai. Each article in
the list shows where it comes from, in place of the earlier labels (`global`, a country code
and `override`):

- **From the platform**: an article the platform provides to every company.
- **From a market** (for example **From Thailand**): an article the platform provides for the
  market your company is in, in place of its general version.
- **Your version**: an article your company changed or added. It takes priority over the other
  two.

You can't change an article from the platform or a market directly: the pencil icon (**Make
your own version**) creates your own version of it. If you delete your version, customers see
your market's version again, or the platform's if your market has none.

## When saving or loading fails

- **Slug format**: the slug identifies the article. It can contain lowercase letters, numbers,
  dashes and underscores. Underscores were not allowed before, so content pages with an
  underscore in their slug could not be saved. Now they can.
- **"An article with this slug already exists at this level. Open that one instead, or use
  another slug."**: your company already has an article of the same kind with this slug. Search
  the list by slug and edit that one.
- **"The change was not saved. Please try again."**: activating, deactivating or deleting did
  not work, and the article is unchanged.
- **"The articles could not be loaded."**: the list could not be read. It does not mean there
  are no articles; refresh the page.

</Staging>
