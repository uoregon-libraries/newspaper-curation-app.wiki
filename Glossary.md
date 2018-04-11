Glossary
===

Terms I've made up which may be important for developers and users:

- **Issue Key**: This is a combination of an LCCN and optional date elements,
  used for finding / selecting a group of issues in bulk.  This concept is used
  by tools such as the issue finder and the bulk upload queue tool.  An issue key's
  format is `LCCN/YYYYMMDDEE`:
  - `LCCN` is required
  - `/YYYY` is optional, but if present must be a four-digit year
  - `MM` is optional, but if present must be a two-digit month
  - `DD` is optional, but if present must be a two-digit day of the month
  - `EE` is optional, but if present must be a two-digit edition number
  - Each optional part must have all other optional pieces before it; e.g., you can't specify `LCCN/MM`