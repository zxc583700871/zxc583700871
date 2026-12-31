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

<details>
<summary>Try the same shipment in your browser without SQL</summary>

Open the [free CSV check](https://consignment-one-sale-trial-2026.xiaoliuliang2024.chatgpt.site/csv-sample-check/#paste) in another tab. Use these fictional rows.

Paste the order into **Order lines** and leave it there for both checks.

```text
order_id,sku,ordered_qty
DEMO-1,MUG,2
```

Paste the first export into **Warehouse records**. Click **Compare rows**. The order calls for two mugs. The warehouse has recorded one so far.

```text
shipment_line_id,order_id,sku,shipped_qty
L1,DEMO-1,MUG,1
```

Replace everything in **Warehouse records** with the later export. Click **Compare rows** again.

```text
shipment_line_id,order_id,sku,shipped_qty
L1,DEMO-1,MUG,1
L2,DEMO-1,MUG,1
```

Now both totals are two. Why the warning? Each line records one mug. Check the packing records before treating those lines as separate shipments. If you combine the data rows from both exports, the check stops because `L1` appears twice.

</details>

For a report with source row numbers, I sell [CSV Quantity Check Pack](https://zhangster573.gumroad.com/l/csv-quantity-check?utm_source=github&utm_medium=referral&utm_campaign=fba_snapshot_2026) for USD 29 once. It compares two prepared CSVs by exact order ID and SKU using Python 3.10+. You select the rows and map the columns first. It has no Amazon connection.

## Does a gzip response fit in 64 KiB?

A game client has a 65,536-byte limit for a decoded message. In this test, a 96-byte gzip sample expanded to exactly that size. A 97-byte sample went one byte over.

When the buffer fills, read one more decoded byte. End of stream means an exact fit. Another byte means the message is too large.

For plain text, [check the UTF-8 byte count in your browser](https://consignment-one-sale-trial-2026.xiaoliuliang2024.chatgpt.site/network-suite/). Try replacing `Harbor` with `港湾`. Both names take six bytes, even though one has six letters and the other has two characters. The checker counts the text before compression.

<details>
<summary>Run the C# example locally in PowerShell 7.7</summary>

Paste this into a fresh PowerShell window. It creates two blocks of zeros in memory. It makes no network calls.

```powershell
Add-Type -TypeDefinition @'
using System;
using System.IO;
using System.IO.Compression;

public static class GzipLimit
{
    public static int Count(byte[] compressed, int limit)
    {
        if (limit < 0) throw new ArgumentOutOfRangeException(nameof(limit));
        using var input = new MemoryStream(compressed);
        using var gzip = new GZipStream(input, CompressionMode.Decompress);
        byte[] buffer = new byte[4096];
        int total = 0;
        while (total < limit)
        {
            int n = gzip.Read(buffer, 0, Math.Min(buffer.Length, limit - total));
            if (n == 0) return total;
            total += n;
        }
        if (gzip.ReadByte() != -1)
            throw new InvalidDataException("Decoded body exceeds limit");
        return total;
    }

    public static byte[] Sample(int size)
    {
        using var output = new MemoryStream();
        using (var gzip = new GZipStream(output, CompressionMode.Compress))
            gzip.Write(new byte[size], 0, size);
        return output.ToArray();
    }
}
'@

$small = [GzipLimit]::Sample(65536)
$large = [GzipLimit]::Sample(65537)
[GzipLimit]::Count($small, 65536)
[GzipLimit]::Count($large, 65536)
```

[GZipStream.Read can return fewer bytes than requested](https://learn.microsoft.com/en-us/dotnet/core/compatibility/core-libraries/6.0/partial-byte-reads-in-streams). That’s why the loop keeps going after a short read.

The first call returns `65536`. The second deliberately raises `Decoded body exceeds limit`. Compressed sizes can vary across runtimes. This counts decoded bytes only. A real client also needs timeouts and a limit on incoming data.

Tested on Windows with PowerShell 7.7.0 and .NET 11.0.0. This example uses the standard library and runs independently of my client.

</details>

## Current development

I sell the [Native Network Client Pack](https://zhangster573.gumroad.com/l/native-network-client-pack?utm_source=github&utm_medium=referral&utm_campaign=gzip_cap_2026) for USD 29 once. This Windows early preview includes Unity C# and C++ client code for your existing server. Its HTTP/1.1 sample lets you set a response limit. Selected Windows Unity Editor, Win64 Mono and C++ checks passed. Unreal Engine builds and Unity IL2CPP remain unverified.

[Software tools and their current requirements](https://zhangster573.gumroad.com/) — my commercial downloads. Their product pages describe what is included and what was tested.

For paid work, the inputs, deliverables, acceptance checks, price and timing must be agreed before work starts. Please keep credentials and real customer records out of public issues.
