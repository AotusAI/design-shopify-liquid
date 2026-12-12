---
name: Shopify (Liquid themes) design rules
description: Shopify (Liquid themes) design edit rules. Use when editing Shopify source from Design Mode or for design changes in that stack.
trigger: manual
---
# Shopify (Liquid themes): Design Mode edit rules

Shopify theme. Sections are sections/<type>.liquid with a {% schema %} block; blocks render with {{ block.shopify_attributes }}.
Change CSS in assets/ or the section's {% stylesheet %}, classes in the markup, and defaults in the section schema or config/settings_schema.json.
Never change store data (products, collections, metafields) or merchant settings in config/settings_data.json from Design Mode.
Text in templates goes through {{ "key" | t }} and locales/*.json.
