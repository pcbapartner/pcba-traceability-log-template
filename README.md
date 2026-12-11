# PCBA Traceability Log Template

A free CSV template for recording PCB assembly traceability: one row per board or lot, linking each serial number to its component lots, SMT process records, test results, rework and shipment.

Use it to agree with your assembly supplier which records they keep before the first build. Records that were not captured on the line cannot be rebuilt later.

## Files

| File | What it is |
| --- | --- |
| `pcba-traceability-field-template.csv` | 41 traceability fields with one example row |

An Excel version with the same fields is on the [PCBA traceability guide](https://pcbapartner.com/blog-static/pcba-traceability-data-oem-guide.html).

## What the fields cover

| Group | Fields |
| --- | --- |
| Board identity | Work order, serial or lot, customer part number, PCB and BOM revision, build date, site, SMT line |
| Components | Reference designators, manufacturer part number, manufacturer, approved supplier, reel or lot ID, date code, quantity used |
| Incoming and storage | Incoming inspection record, MSL storage record |
| SMT process | Feeder or loading verification, stencil revision, reflow profile ID |
| Inspection and test | SPI, AOI, X-ray, ICT and FCT results, firmware version, programming checksum |
| Rework and quality | Rework record, nonconformance ID, retest result, final inspection, release status |
| Shipment and ownership | Shipment lot, customer PO, record owner, retention date, evidence path, notes |

Not every product needs every field. Lot-level traceability is often enough for consumer products. Unit-level records make sense when a field failure is expensive or a customer standard asks for it. Agree the level in writing before the RFQ is final.

## How to use it

1. Delete the columns you will not require, and mark the ones that are mandatory.
2. Send the trimmed template with your RFQ so the supplier can quote the record keeping.
3. Ask for one completed example row from the first article build, and check it against a real board.
4. Agree how long records are kept and how you can request them after shipment.

## More

- [PCBA traceability and board genealogy guide](https://pcbapartner.com/blog-static/pcba-traceability-data-oem-guide.html)
- [SMT setup verification checklist](https://pcbapartner.com/blog-static/smt-line-audit-before-pcba-production.html)

Maintained by [PCBA Partner](https://pcbapartner.com), a PCB assembly factory in Dongguan, China.

## License

CC BY 4.0. You can copy and adapt the template, including for commercial use, with attribution.
