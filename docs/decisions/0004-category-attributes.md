# 0004 · Give each category a typed attribute table

**Status:** Proposed · **Date:** 2026-12-31

## Drivers

Colour and volume decide identity, so wrong values must be hard to store. The next categories need different attributes.

## Recommendation

Keep shared fields on `variants`. Put colour and volume in `ink_bottle_variants`. Add one such table for each later category. Use JSONB only for raw page attributes, decision evidence and check details.

## Strongest alternative

**A JSONB `attributes` column on `variants`.** It needs no migration for a new category. The database would no longer reject a missing volume or a mistyped unit, and the rules would live only in application code.

## Trade-offs and cost

One extra join, and one small migration per category. Both are negligible at this scale.

## Reconsider when

There are more than about five categories, or a category has many optional attributes that do not affect identity.

## Migration path

Copy typed columns into JSONB in one migration, validate, then switch reads. The unique `variant_key` is already category-neutral, so identity does not change. The [test against calculators and paper](../database/schema.md#relational-attributes-or-jsonb) is in the schema.
