# Microsoft Defender Certificate Renewal Checker

A KQL query for Microsoft Defender XDR Advanced Hunting that helps IT operations teams investigate certificate expiration alerts and identify potential replacement certificates on the same device.

## Features

* Looks up an original certificate by its thumbprint.
* Extracts the Common Name from the certificate's `IssuedTo` field.
* Finds certificates with the same Common Name and DeviceId.
* Retrieves the latest available device name using `DeviceInfo`.
* Classifies matching certificates and sorts them by expiration date.
* Performs read-only analysis without modifying certificates or devices.

## Requirements

Access to Microsoft Defender XDR Advanced Hunting and data from the `DeviceTvmCertificateInfo` and `DeviceInfo` tables.

## Usage

1. Open Advanced Hunting in the Microsoft Defender portal.
2. Copy the contents of [Certificate-Renewal-Checker.kql](Certificate-Renewal-Checker.kql) into the query editor.
3. Replace `INSERT_OLD_THUMBPRINT` with the original certificate's thumbprint.
4. Run the query and review the matching certificates.

## Output

| Column | Description |
| --- | --- |
| DeviceName | Latest available device name |
| CommonName | Certificate subject Common Name |
| Path | Certificate path reported by Defender |
| IssueDate | Certificate issue date |
| ExpirationDate | Certificate expiration date |
| Thumbprint | Certificate fingerprint |
| Status | Classification assigned by the query |

## Status definitions

| Status | Meaning |
| --- | --- |
| `To be expired(original certificate)` | Matches the supplied thumbprint, regardless of its expiration date. |
| `Renewed` | Another certificate with the same Common Name on the same device and an expiration date later than the current time. |
| `other expired certificates` | Other matching certificates that do not satisfy the future-expiration condition, including missing or unparseable expiration dates. |

## Limitations

* `Renewed` indicates a potential replacement, not proof of renewal. The query does not compare the candidate's expiration date with `OldExpiration`, even though the latter is calculated.
* The original certificate must still be present in the available inventory and have a nonempty Common Name.
* Both inner joins require matching records, including a corresponding `DeviceInfo` record.
* A shared Common Name does not establish identical certificate properties, trust, validity in all respects, or application bindings.
* Results depend on the completeness and freshness of Defender inventory data. The query does not confirm that an application actively uses the replacement certificate.

## References

* [DeviceTvmCertificateInfo](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicetvmcertificateinfo-table)
* [DeviceInfo](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-deviceinfo-table)
