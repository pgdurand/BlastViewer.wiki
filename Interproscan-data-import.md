## About Interproscan in BLAST Viewer

Starting with BLAST Viewer release 5.5.0, it is possible to import XML or GFF3 data files produced by Interposcan.

## How to import IPRscan data files?

First of all, import BLAST results into BLAST Viewer:

[[https://github.com/pgdurand/BlastViewer/blob/master/doc/iprscan_import_blastx.png]]

Such results should contain same queries as the ones provided to Interproscan to predict functional domains. Indeed, BLAST Viewer import these domains using query IDs.

As soon as BLAST results have been imported, one can see on the summary overview panel that no classification data is available:

[[https://github.com/pgdurand/BlastViewer/blob/master/doc/iprscan_blastx.png]]

Now, switch to the "Query/hit table":

[[https://github.com/pgdurand/BlastViewer/blob/master/doc/iprscan_switch_table.png]]

And click on the "Import IPRscan" button:

[[https://github.com/pgdurand/BlastViewer/blob/master/doc/iprscan_import_ipr_gff3.png]]

Select all IPRscan data files to import (here GFF3 format):

[[https://github.com/pgdurand/BlastViewer/blob/master/doc/iprscan_import_gff3.png]]

BLAST Viewer opens a new frame containing the merge of BLASTx results and Inteproscan predictions:

[[https://github.com/pgdurand/BlastViewer/blob/master/doc/iprscan_overview.png]]

By switching again to the "Query/hit table" panel, one can see that "Query classification" column is filled in with Inteproscan data:

[[https://github.com/pgdurand/BlastViewer/blob/master/doc/iprscan_xml_import.png]]

Using "Classifications" button (bottom right of the Query/hit table), you can control types of classification displayed in that table.