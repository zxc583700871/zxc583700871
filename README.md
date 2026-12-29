# Zhiyi Zhang

I build small software tools and checks for data jobs and networked applications.

## A runnable example

[Whole-run evidence pack](https://github.com/zxc583700871/whole-run-evidence-pack) shows why a successful exit and a saved file do not always mean the job finished.

One Node.js process saves a checkpoint after 3 of 6 fictional rows. Another reads all 6. Both exit successfully. A separate check keeps the partial run incomplete and marks only the second run complete. Output quality is checked separately.

The repository includes the producer, checker, pinned dependencies and replay commands. Its recorded Windows run passed 20 test cases, including nested cases. Linux and macOS were not independently tested. This is a personal project with fictional data, not a client case study.

- [Source and replay steps](https://github.com/zxc583700871/whole-run-evidence-pack#readme)
- [Published work sample](https://contra.com/p/rFe2gNOW-whole-run-completion-checks-for-nodejs-batch-jobs)

## Check a shipment export before counting units

A customer orders two of the same item. The first export shows one. The next export repeats that first row and adds the second unit. Adding both files gives **three**. The later file alone shows **two**. This example uses two snapshots of the same order.

<details>
<summary>Run the example in SQLite with fictional data</summary>

```sql
WITH lines(snapshot, shipment_id, shipment_item_id, units) AS (
  VALUES ('early', 'BOX-A', 'L1', 1),
         ('later', 'BOX-A', 'L1', 1),
         ('later', NULL,    'L2', 1)
)
SELECT snapshot,
       SUM(units) AS units_in_file,
       COUNT(NULLIF(TRIM(shipment_id), '')) AS rows_with_shipment_id,
       COUNT(DISTINCT NULLIF(TRIM(shipment_item_id), '')) AS distinct_line_ids
FROM lines
GROUP BY snapshot
ORDER BY snapshot;
```

| Export | Units | Rows with a shipment ID | Distinct line IDs |
| --- | ---: | ---: | ---: |
| early | 1 | 1 | 1 |
| later | 2 | 1 | 2 |

Line `L2` has no shipment ID. Filtering it out would hide one unit. Check whether each line ID is present, unique within its file and stable across exports. If an ID is missing or reused, check the source before merging anything.

[Amazon’s FBA report reference](https://developer-docs.amazon.com/sp-api/docs/report-type-values-fba) lists both fields and describes reporting delays. Compare complete exports covering the same orders and cutoff. A missing row alone cannot tell you whether an item shipped.

</details>

For a report with source row numbers, I sell [CSV Quantity Check Pack](https://zhangster573.gumroad.com/l/csv-quantity-check?utm_source=github&utm_medium=referral&utm_campaign=fba_snapshot_2026) for USD 29 once. It compares two prepared CSVs by exact order ID and SKU using Python 3.10+. You select the rows and map the columns first. It has no Amazon connection.

## Current development

Native C# and C++ network clients, with Java, Python and Go server components. The current commercial versions are Windows early previews with selected checks. Unreal Engine and Unity IL2CPP acceptance remain unfinished.

[Software tools and their current requirements](https://zhangster573.gumroad.com/) — my commercial downloads. Their product pages describe what is included and what was tested.

For paid work, the inputs, deliverables, acceptance checks, price and timing must be agreed before work starts. Please keep credentials and real customer records out of public issues.
