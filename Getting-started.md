# Getting started

The current interface is sparse and consists of two panels; the editor on the left and the console on the right.  
There are four buttons above these panels which perform various things.

**Examples**  
Some example recipes.

**Run Query**  
View results in the browser.  
*If queries are complex, this can slow down the browser.*  

**Browse Activities**  
View results in d-portal.

**Download XSON**  
Download data in various formats without viewing results in the browser.

You can drag the partition to increase or decrease the space of either panel.  

## Data formats

Downloads of data is available as csv, json, xml and html.

The html option will only work at the top level of an activity or an organisation file; ie. when `select *`, the root needs to be at either `/iati-activities/iati-activity` or `/iati-organisations/iati-organisation`.

The html option is a Print-friendly version of SAVi (Simple Activity Viewer).

Replace `/#` in the url with `?form=csv&sql=` to get the query link in different formats.  