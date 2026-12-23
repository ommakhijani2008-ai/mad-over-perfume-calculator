# Mad Over Perfume Batch Calculator

A small, browser-based calculator for planning perfume batches. It calculates fragrance oil, fixative and ethanol from bottle size, oil concentration, fixative percentage and bottle count.

## Run it

1. Download or clone this repository.
2. Open `index.html` in any modern web browser.
3. Enter the batch size, oil concentration, fixative percentage and number of bottles.
4. Select **Calculate batch**.

No installation, account or internet connection is required.

## Calculation method

- Fragrance oil = batch size × oil concentration
- Fixative = batch size × fixative percentage
- Ethanol = batch size − fragrance oil − fixative

The fixative percentage is treated as a percentage of the total finished batch. If a supplier gives a different basis, follow the supplier's specification and adjust the calculation accordingly.

## Safety and limitations

This tool performs volume arithmetic only. It does not determine whether a formula is safe, stable, skin-compatible or compliant with IFRA or local rules. Check current supplier documentation, applicable limits and regulations before making or selling a product. Do not assume every aroma chemical is a fixative.

## Contributing

Suggestions and improvements are welcome. Please open an issue describing the change, or submit a pull request.

## License

MIT License. See `LICENSE`.
