# Detections

This folder contains detection queries and rules I have written and tested in lab environments, with an explanation of what each one looks for.

I only test detections on practice data or my own home lab.

## How each detection is structured
1. **Name and goal:** what behaviour it detects
2. **Data source:** the log type used (for example Windows event logs, firewall logs, DNS logs)
3. **Query or rule:** the code, with the tool named (Splunk SPL, KQL, Sigma and so on)
4. **How it works:** a plain explanation of each part
5. **MITRE ATT&CK mapping**
6. **How I tested it:** the practice data used and the result
7. **False positives:** what legitimate activity could trigger it
8. **Tuning ideas**

## File naming
`tool-detection-name.md`, in lowercase with hyphens, for example `splunk-failed-logins.md`

## Detection index
| Detection | Tool | Technique | Tested on | File |
|---|---|---|---|---|
