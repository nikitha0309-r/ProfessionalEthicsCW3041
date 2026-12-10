# 3. Data Control & Portability

This evaluation examined DoHabit's import/export workflow, local data persistence, deletion, and potential recovery of diary content. Testing used Firefox on Windows and the evaluator's own test data, including a diary note containing **“Roses are red”** that was created and deleted before the Firefox folders were copied. Manual application tests were combined with Autopsy 4.23.1 and a separate, assisted database examination. Findings distinguish successful application operations from stronger claims about confidentiality or permanent erasure.

## 3.1 Import, export, and restoration

Manual testing confirmed that DoHabit could export a JSON backup and import it successfully. The test data were restored as expected, supporting user control over backup and transfer between DoHabit instances. This establishes successful restoration for the tested sample; it does not establish compatibility with other applications or every future DoHabit version.

The export interface offers optional password protection and explicitly states that leaving the password blank produces an unencrypted backup. The import interface requests a password for an encrypted backup. Figures 1 and 2 document these interfaces; the restoration outcome is based on the evaluator's manual test, rather than the screenshots alone. No separate results are claimed here for corrupted files or incorrect passwords.

![DoHabit export dialog offering optional backup encryption](images/password-export-backup.png)

*Figure 1. Optional password protection during export, with an explicit warning about unencrypted backups.*

![DoHabit import dialog requesting the backup password](images/password-import-backup.png)

*Figure 2. Password prompt when importing an encrypted backup.*

## 3.2 Encryption of the exported backup

The supplied [backup JSON](evidence/backup/DoHabit_backup_2026-12-10_16-44.json) identifies its format as `dohabit-encrypted-backup`, version 1. It contains encryption metadata and a Base64-encoded payload instead of readable habit and diary records. Base64 alone would not demonstrate encryption; therefore, the matching export implementation in the cached application code was also inspected.

| Property | Verified finding |
| --- | --- |
| Encryption implementation | AES-GCM with a 256-bit key |
| Password-derived key | PBKDF2 using SHA-256 |
| Iterations | 310,000 |
| Salt and IV lengths | 16 bytes and 12 bytes respectively |

The implementation generates the salt and IV using `crypto.getRandomValues`. These findings support genuine password-based encryption of exports, rather than password protection being only an interface restriction. The inspection did not independently decrypt this particular file or constitute a complete cryptographic audit. Its SHA-256 hash was recorded and remained unchanged. The [inspection evidence](evidence/backup/encryption-evidence.json) includes the relevant code excerpt and hash.

## 3.3 Autopsy recovery method

This experiment was inspired by Kimak, Ellman and Laing's (2014) [*Some Potential Issues with the Security of HTML5 IndexedDB*](https://doi.org/10.1049/cp.2014.0971), which investigated browser-storage recovery using EnCase. The present experiment adapted that idea using Autopsy and copied Firefox files; it was not a direct replication of their procedure.

The copied Firefox profile and local-cache folders were added to the `DoHabitTest` case as **Logical Files**. File Type Identification and Keyword Search were selected. Searches used “Roses are red” and “Roses”. An initial search reported that no files had been indexed; processing was repeated with Keyword Search and Solr indexing enabled, allowing subsequent searches. Autopsy's documentation distinguishes searches during ingest from later searches requiring full-text indexing. [Autopsy Keyword Search](https://sleuthkit.org/autopsy/docs/user-docs/4.23.0/keyword_search_page.html)

Keyword hits were reviewed using their source paths and surrounding text. The Strings and Hex views were used when indexed text was unavailable. SQLite tables were inspected through the Application viewer. However, the viewer displayed “BLOB Data not shown” for binary values, so its output alone could not establish whether diary text remained.

The complete [generated Autopsy HTML report](evidence/autopsy/report.html), including its supporting files, accompanies this section. A [portable navigation page](evidence/autopsy/index.html) provides direct links to its pages. Relevant exported results are reproduced below:

| HTML report item | Recorded result and interpretation |
| --- | --- |
| Case and source | `DoHabitTest`; one source, `LogicalFileSet1` |
| Processing history | First ingest cancelled; second Keyword Search ingest completed |
| Keyword results | Six exported rows, including repeated hits |
| Hit context | Four “proses” hits in another site's cache; two “roses” hits in Firefox's internal `chrome/fs` storage |
| Evidential value | No exported hit demonstrates recovery of the deleted DoHabit note |

The report's keyword-list heading “Roses are red” must not be mistaken for a recovered phrase: the displayed hit strings and source paths are the evidence.

## 3.4 Database findings, deletion, and persistence

A separate examination targeted `storage/default/https+++dohabit.app`. The 44 supplied files were hashed, copied to a working directory, and checked again afterward. Both source and working-copy hashes remained unchanged. SQLite databases were opened read-only; integrity checks passed. Snappy-compressed values and Firefox's structured-clone IndexedDB records were decoded. Searches covered raw ASCII/UTF-16 text, complete recoverable compressed database fragments, and 34 decoded cache bodies with verified Firefox checksums.

IndexedDB contained current records for achievements, habits, notes, and user state. The current notes record contained **“Hello Diary!”**, while local storage contained language and settings entries. Neither active notes nor the examined recoverable fragments contained “Roses are red”. One unused database fragment contained another copy of the current “Hello Diary!” state. Both supplied write-ahead logs were empty. [Recovery findings](evidence/recovery/findings.txt)

The supported conclusion is that the deleted target was absent from the active diary records and **was not recovered under the tested conditions**. Permanent erasure was not established. Logical-file collection excludes unallocated filesystem space; no full-disk recovery was performed. Incomplete or overwritten fragments could also escape the applied methods. [Autopsy data sources](https://sleuthkit.org/autopsy/docs/user-docs/4.23.0/ds_page.html)

## 3.5 Confidentiality of existing browser data

Existing diary content was decoded without an application-specific password or decryption key. This demonstrates that the examined browser-stored values lacked additional application-level encryption. It does not establish whether Windows disk encryption was enabled. Export encryption therefore protects a different copy of the data and does not automatically protect Firefox's stored records.

This creates a confidentiality risk if another person can access the browser profile, particularly on a shared account. However, the experiment did not demonstrate access between separate Windows or DoHabit accounts. File access permissions remain relevant. OWASP similarly warns that access to a browser profile permits reading IndexedDB data and recommends considering encryption and key management for sensitive local information. [OWASP client-side database guidance](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html#client-side-databases)

## 3.6 Application of SE Code clauses 3.13 and 3.14

**Clause 3.13** concerns accurate data obtained ethically and lawfully and used only with appropriate authorization. The investigation used the evaluator's own test records and supplied profile copies. Unrelated keyword hits were excluded from conclusions about DoHabit. Readability of a supplied profile was not presented as proof of unauthorized cross-user access. This clause also supports clear explanations of what export, import, and deletion actually do, allowing users to make informed decisions about their data. [IEEE-CS/ACM Software Engineering Code](https://www.computer.org/education/code-of-ethics)

**Clause 3.14** concerns preserving data integrity while accounting for outdated or flawed information. Successful restoration supports this requirement for the tested sample. Hash verification and read-only analysis preserved evidential integrity during the supplementary examination. Nevertheless, restoring an older backup can potentially reintroduce records deleted after that backup was created. Such restoration should be distinguished from deletion failure, and backup age and replacement/merge behavior should be made clear to users. This older-backup scenario was not separately tested. [IEEE-CS/ACM Software Engineering Code](https://www.computer.org/education/code-of-ethics)

The results support DoHabit's basic portability and optional encrypted backups. Remaining concerns are the confidentiality of accessible browser-profile data and the limits of deletion assurances. The evidence supports logical removal of the target from current records, rather than a claim of guaranteed forensic erasure.
