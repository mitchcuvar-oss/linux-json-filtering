# Filtering JSON inventory records with jq and PowerShell

I used two command-line environments to answer different questions about a JSON tool inventory. One query searches descriptions. The other selects records by a command flag. Both return only the tool names so the result is easy to review.

**Stack:** Kali Linux, jq, PowerShell and JSON. [Original report and screenshots](cuvar-dtu267-IS1003_Lab-05%20%282%29.pdf)

```mermaid
flowchart TD
    A[JSON inventory] --> B[jq description filter]
    A --> C[PowerShell flag filter]
    B --> D[Matching tool names]
    C --> D
```

## Try the example

The [sample inventory](sample.json) uses fictional records. Run each command in this folder using its corresponding shell. Install jq for the first command or PowerShell 7 for the second.

```sh
jq -r '.[] | select(.description | test("hash|password"; "i")) | .tool' sample.json
```

Expected output is `Checksum Viewer` and `Policy Reader`.

```powershell
Get-Content -Raw ./sample.json | ConvertFrom-Json |
    Where-Object { $_.flags -contains '-m' } |
    Select-Object -ExpandProperty tool
```

Expected output is `Checksum Viewer`. The sample stores flags as an array so the exact match excludes `-more`. The original report also explores regex matching and explains how the array iterator changes which record is being tested.
