##Download latest release

The most easy way to use BlastViewer Tool consists in downloading an official release. It is made of a single Java binary archive file:

    blastviewer-x.y.z.jar

It is available from this Github page: check [Releases](https://github.com/pgdurand/BlastViewer/releases) tab and download the latest release.

We invite all users to start working with that "jar" file, as explained in the next section. 

*Notice for developers:* this unique JAR file is absolutely not intended to be embedded within any other applications since it contains all the dependencies (third-party libraries) into a single large file. So, if you want to include BlastViewer into some other softwares, start from its source code (git clone).

##Requirements

Use a [Java Virtual Machine](http://www.oracle.com/technetwork/java/javase/downloads/index.html) 1.7 (or above) from Oracle. 

As a result of using Java, BlastViewer is available for Linux, Mac OSX and Windows systems.

*Not tested with any other JVM providers but Oracle... so there is no guarantee that the software will work as expected if not using Oracle's JVM.*

##Start the graphical interface

After retrieving an official release of the BlastViewer software (see [here](https://github.com/pgdurand/BlastViewer/releases)), you can start it quite easily from a Terminal (Linux, Mac OSX and Windows):

    java -jar blastviewer-x.y.z.jar

Windows, Mac OSX systems: you can also double click on the "jar" file to start the software.

##What is an XML BLAST result file?

BlastViewer is capable of reading legacy NCBI XML file. This is the result file you can create when using the following argument of BLAST+:

    -outfmt 5 

For those of you that are still using the legacy BLAST (_i.e. blastall_), use this argument:

    -m 7

And for those of you that are using [PLAST](http://plast.inria.fr/), use this argument:

    -m 4
