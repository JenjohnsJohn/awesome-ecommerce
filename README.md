# awesome-ecommerce

E-commerce resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [shopify.dev/docs](https://shopify.dev/docs)
- [docs.medusajs.com](https://docs.medusajs.com/)
- [docs.saleor.io](https://docs.saleor.io/)
- [docs.stripe.com/testing](https://docs.stripe.com/testing)

## Practical comparison

Create a sandbox cart with a price change between quote and confirmation. Require the shopper to accept the revised total.

Compare hosted and self-managed checkout for refunds, localization and order recovery.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
