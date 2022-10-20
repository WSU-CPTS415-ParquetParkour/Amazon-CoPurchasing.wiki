# File Directory Structure

Approved: 2022-10-19

| Path      | Use/Contains                      |
|:----------|:----------------------------------|
| ./bin     | Scripts and executables           |
| ./data    | Source data                       |
| ./db      | DML, DDL, & 'view' scripts        |
| ./etc     | Configuration files               |
| ./lib     | Custom library or helper files    |
| ./ui      | UI code and assets                |

* The following assumptions were made to help construct the above proposal.
  * Currently structured around a client-side UI, some adjustments may be needed if we decide to go with a web-based UI instead.
  * To keep the overall repo size down, the raw data file(s) from SNAP will be excluded in the ./data directory.
