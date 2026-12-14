# Contributing

Thank you for helping improve the BallisticCalculator.com Open Ballistics Dataset. The canonical home of the dataset is https://ballisticcalculator.com/data; this repository mirrors it. Corrections matter more than volume.

## What we accept

- **Corrections** to an existing row, with the source that shows the right value.
- **New bullets** for the length table, with manufacturer, bullet name, diameter, weight and overall length.
- **Measured lengths** from your own calipers, if you say how and when you measured them.
- **New factory loads** for the cartridge tables, with the maker's published BC, drag model, muzzle velocity and a link to the maker's page.

## What we do not accept

- Rows copied wholesale from another database, app export or compiled list.
- Values with no source.
- Manufacturer marketing text, images or documents.

## How to submit

1. Open an issue describing the correction or addition, or a pull request that edits the CSV and the matching JSON.
2. Include, for every changed or new row: `source_type` (`manufacturer`, `measured`, `compilation`, `contributor`), `source_name`, and `source_url` if there is one. For a new bullet added by BallisticCalculator.com or a contributor, set `source` to `ballisticcalculator` only if it was added by the site; otherwise describe the origin in the issue.
3. Use inches for lengths and diameters and grains for weight. Do not convert units in the file.
4. Keep `bullet_id` values unchanged. New rows get the next free ID.
5. Check the files against the schemas in `schema/`.

## Review

A maintainer checks each submission against its source before merging, and accepted changes are published on https://ballisticcalculator.com/data first. By submitting, you agree that your contribution is released under CC BY 4.0 and that you have the right to share it.

## Reporting a problem privately

Use the contact page at https://ballisticcalculator.com/contact.
