# PAPI – Pink Analytical Plastic Index

PAPI is a free, browser-based tool that scores the single-use plastic footprint of an analytical method with ten criteria (0–10 each, total 0–100):

1. Plastic mass per reportable sample
2. Single-use items per reportable sample
3. Reuse
4. Recyclability of the polymers
5. Recycled or bio-based content
6. Contamination of the plastic waste
7. End-of-life route
8. Micro- and nanoplastic release
9. Additive leaching into the sample
10. Packaging

Item masses can be weighed or taken from 37 reference masses traced to manufacturer specifications or published laboratory data. The result is a pink ten-segment pictogram that can be downloaded as PNG or SVG; answers can be saved and reloaded as a JSON file.

**Use online:** https://drahmedeemad-creator.github.io/PAPI/

The tool is a single HTML file (`index.html`). It runs entirely in the browser and sends no data anywhere. To use it offline, download `index.html` and open it in any modern browser.

## Contents

- `index.html` – the PAPI tool
- `reference_masses.csv` – the 37 reference masses with polymer and source
- `case_studies/` – PAPI answer files for the ten published methods assessed in the accompanying article (load them with "Load answers")

## Author

Ahmed Emad F. Abbas, Analytical Chemistry Department, Faculty of Pharmacy, October 6 University, 6 October City, Giza 12585, Egypt. ORCID: 0000-0002-7098-8662. E-mail: dr.ahmedeemad@gmail.com

## License

MIT License (see `LICENSE`).
