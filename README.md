# OECD CARF XML Schema v1.5 (`CARFXML_v1.5.xsd`) — Error Codes (1–46) & Synthetic XML Samples

Open technical reference for Chartered Accountants, Principal Points of Contact (PPoCs), Compliance Officers, and Engineers preparing **2026/2027 OECD Crypto-Asset Reporting Framework (CARF XML Schema v1.5)** returns across **UK HMRC**, **Cayman Islands DITC**, and **EU DAC8** (`urn:oecd:ties:carf:v1`).

- **Free Local Browser XSD v1.5 + 44-Rule Validator (0 Bytes Uploaded):** [https://carfforge.com/app/?tab=validator](https://carfforge.com/app/?tab=validator)
- **1-Click Sample Excel-to-CARF-XML Workbook & Reconciliation Schedule:** [https://carfforge.com/app/?tab=compiler&demo=sample](https://carfforge.com/app/?tab=compiler&demo=sample)
- **Practitioner Filing Guides (Excel Template, UK HMRC May 2027, Cayman DITC, CARF703 Nil-Report, EU DAC8):** [https://carfforge.com/guides/](https://carfforge.com/guides/)
- **Searchable CARF & HMRC Error Code Catalog (1–46):** [https://carfforge.com/errors/](https://carfforge.com/errors/)

---

## Why Passing `CARFXML_v1.5.xsd` Alone Still Triggers Portal Rejections

Raw XSD schema validation checks XML element syntax, but national tax portals (such as UK HMRC `hmrc/carf-reporting`) enforce strict semantic and lifecycle business rules outside the XSD:

1. **The `NOTIN` Attribute Trap (Codes 32–34):** `<TIN issuedBy="GB" unknown="true">NOTIN</TIN>` is XSD-valid, yet triggers an immediate HMRC business-rule rejection. When `TIN` is `NOTIN`, `unknown="true"` is required and `issuedBy` **must be omitted**.
2. **Exact Filename = `<MessageRefId>` Rule (Code 11):** Your uploaded `.xml` filename (minus `.xml`) must match `<MessageRefId>` character-for-character.
3. **`CARF703` Nil-Report Structure (Code 6):** When `<MessageTypeIndic>` is `CARF703`, `<CARFBody>` must be omitted completely.
4. **Child `<DocRefId>` Prefix Rule (Code 21):** Under UK HMRC rules, every `<DocRefId>` must start with the parent `<MessageRefId>` string.
5. **Prohibited Comments, CDATA & 4-Byte Emojis (Codes 3 & 46):** XML comments, `CDATA` blocks, and 4-byte Unicode characters inside names or addresses cause file-level rejections.

---

## Complete OECD CARF v1.5 & UK HMRC Error Code Directory (Codes 1–46)

> Note: In HMRC's published `ErrorContentMapper.scala`, slots **2** and **25** are unassigned/unmapped.

| Code | Rule Title | Origin | Checked by XSD? | Remediation & Examples |
| :--- | :--- | :--- | :--- | :--- |
| **Code 1** | Disallowed characters or forbidden sequences | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-1/) |
| **Code 2** | Unmapped / reserved HMRC error code | Unmapped in HMRC | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-2/) |
| **Code 3** | Emoji characters are not allowed | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-3/) |
| **Code 4** | Mandatory values contain only non-printable characters | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-4/) |
| **Code 5** | Test data DocTypeIndic values are not allowed | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-5/) |
| **Code 6** | CARFBody presence does not match MessageTypeIndic | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-6/) |
| **Code 7** | Multiple CARFBody elements in one file | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-7/) |
| **Code 8** | Missing or mismatched SendingEntityIN (RCASP ID) | UK HMRC Specific | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-8/) |
| **Code 9** | MessageRefId format violates HMRC naming rules | UK HMRC Specific | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-9/) |
| **Code 10** | Duplicate MessageRefId from previous submission | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-10/) |
| **Code 11** | Filename does not match MessageRefId or contains invalid characters | UK HMRC Specific | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-11/) |
| **Code 12** | ReportingPeriod must be YYYY-12-31 | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-12/) |
| **Code 13** | ReportingPeriod year is earlier than 2026 | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-13/) |
| **Code 14** | ReportingPeriod year is in the future | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-14/) |
| **Code 15** | ReportingPeriod does not match previous submission | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-15/) |
| **Code 16** | Invalid combination of MessageTypeIndic and DocTypeIndic | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-16/) |
| **Code 17** | OECD0 used outside RCASP element | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-17/) |
| **Code 18** | CorrDocRefId is only allowed for OECD2 or OECD3 | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-18/) |
| **Code 19** | Missing CorrDocRefId for OECD2 or OECD3 | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-19/) |
| **Code 20** | RCASP deletion requires deleting all CryptoUsers | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-20/) |
| **Code 21** | DocRefId format violates HMRC naming rules | UK HMRC Specific | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-21/) |
| **Code 22** | Duplicate DocRefId | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-22/) |
| **Code 23** | Unknown DocRefId for OECD0 resend | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-23/) |
| **Code 24** | Obsolete DocRefId for OECD0 resend | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-24/) |
| **Code 25** | Unmapped / reserved HMRC error code | Unmapped in HMRC | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-25/) |
| **Code 26** | CorrMessageRefId is not permitted in DocSpec | UK HMRC Specific | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-26/) |
| **Code 27** | CorrDocRefId does not match same section type in prior submission | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-27/) |
| **Code 28** | Duplicate or unmatched CorrDocRefId | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-28/) |
| **Code 29** | CorrDocRefId does not match the latest valid DocRefId | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-29/) |
| **Code 30** | OECD0 resend cannot include CorrDocRefId | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-30/) |
| **Code 31** | CryptoUsers CorrDocRefId belongs to different RCASP or ReportingPeriod | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-31/) |
| **Code 32** | TIN unknown="true" must have value NOTIN | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-32/) |
| **Code 33** | NOTIN requires unknown="true" and forbids issuedBy | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-33/) |
| **Code 34** | TIN missing value or required issuedBy / unknown attributes | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-34/) |
| **Code 35** | IIN missing issuedBy attribute | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-35/) |
| **Code 36** | IN missing issuedBy or INType attributes | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-36/) |
| **Code 37** | IN value NOTIN requires INType="Other" | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-37/) |
| **Code 38** | BirthDate is out of allowed date range | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-38/) |
| **Code 39** | Individual RCASP BirthDate must be 1900-01-01 | UK HMRC Specific | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-39/) |
| **Code 40** | RCASP section is missing Nexus element | UK HMRC Specific | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-40/) |
| **Code 41** | OtherNexus is stronger than RCASP Nexus | UK HMRC Specific | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-41/) |
| **Code 42** | CARF906 and CARF907 nexus values are disallowed | UK HMRC Specific | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-42/) |
| **Code 43** | Individual CryptoUsers cannot have ControllingPerson | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-43/) |
| **Code 44** | Missing CryptoUsers for CARF701 without OtherNexus | UK HMRC Specific | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-44/) |
| **Code 45** | Missing CryptoUsers for CARF702 with RCASP OECD0 | UK HMRC Specific | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-45/) |
| **Code 46** | Transaction Amount cannot be negative | OECD Common v1.5 | No (Portal Rule) | [Fix Guide →](https://carfforge.com/errors/carf-error-code-46/) |

---

## Synthetic XML Test Fixtures (`/samples`)

- [`samples/GB2026GB-ZMCAR0000000001-NIL01.xml`](./samples/GB2026GB-ZMCAR0000000001-NIL01.xml) — Schema-valid `CARF703` Zero-Activity Nil-Report (no `<CARFBody>`, aligned filename and `MessageRefId`).
- [`samples/GB2026GB-ZMCAR0000000001-001.xml`](./samples/GB2026GB-ZMCAR0000000001-001.xml) — Schema-valid synthetic `CARF701` return passing all 44 UK HMRC & OECD CARF v1.5 checks.
- [`samples/common-notin-and-filename-traps.xml`](./samples/common-notin-and-filename-traps.xml) — Synthetic negative test demonstrating Rule 3 (XML comment), Rule 11 (filename mismatch), Rule 33 (`NOTIN` with `issuedBy`), and Rule 46 (4-byte emoji).

---

## License & Attribution

Documentation and synthetic XML test fixtures are released under **MIT / CC-BY-4.0** for compliance testing. Maintained by **[CARFForge](https://carfforge.com)** — Zero-Data Custody OECD CARF XML v1.5 conversion, reconciliation schedules, and signed SHA-256 working papers.
