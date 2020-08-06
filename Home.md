Development of file format signatures follows four basic steps: collection of a corpus of test files, identification of files to examine, examination of those files, and creation of the signature.

1. Collection of test files

Sample files can be found in institutional archives, online archival repositories (such as the Internet Archive), at online FTP sites, and at various websites devoted to preserving historical electronic files.

For this document I will be using files collected from the modland.com website. The site says "probably the largest module archive in the world. Currently there are 456411 modules online in 374 different formats, old and new!"

These mods are sound files used by computer games created from the 1980's onward. Few file format specifications existed at the time, so game creators developed their own formats for uses in games. The Modland collection is a fantastic resource to practice PRONOM signature development on. The website also maintains a collection of file format specifications, which are a great resource to use in the development of signatures.

Commands used in this document are all running in a Linux environment, but can be also run on Windows machines running appropriate software environments.

The modland website can be downloaded in it's entirety using the wget command.

`wget -m modland.com`

In the root directory of the site is a file called allmods.zip which contains a 25MB text file listing all of the files on the site. Here are the first 10 files listed.

<PRE>259547	Ace Tracker/505/bekiffte maschinen.am
116994	Ace Tracker/505/blazing wings.am
73421	Ace Tracker/505/blocks.am
45667	Ace Tracker/505/calling.am
395546	Ace Tracker/505/corridor extreme.am
16774	Ace Tracker/505/dazed.am
646599	Ace Tracker/505/distant.am
14779	Ace Tracker/505/dsp chip.am
20523	Ace Tracker/505/eclosure.am
39842	Ace Tracker/505/egzacutable.am</PRE>

2. Identification of files to examine

Once you have gained familiarity with the modland collection, you will be able to check if these files in the Ace Tracker format have documentation associated with them. The file format documents are located in the pub/documents/format_documentation/ directory. Unfortunately there is no documentation for this format.

The Ace Tracker files are located at /pub/modules/Ace Tracker/. There are a total of 57 .am files in the collection. Copy those files to a single directory.

3. Examination of files.

I begin my examination of these files by running the Unix 'file' command on the files.

<PRE>file *`

0 00.am:                 data
1-800-natalie.am:        data
20000.am:                data
400 beats.am:            data
a long time apart 1.am:  data
a perfect moment.am:     data
ace 2 introduction.am:   data
behind a slime gate.am:  data
bekiffte maschinen.am:   data</PRE>

No help there, the file format signature is not recognized by the file command. Next I run siegfried against the files (siegfried uses the PRONOM format signature database.)

`sf *`

<pre>filename : '0 00.am'`
`filesize : 66418`
`modified : 2017-12-24T01:31:28-05:00`
`errors   : `
`matches  :`
  `- ns      : 'wikidata'`
    `id      : 'UNKNOWN'`
    `format  : `
    `version : `
    `mime    : `
    `basis   : `
    `warning : 'no match; possibilities based on extension are fmt/917, fmt/918, fmt/919, fmt/920, fmt/921'`
</pre>
Siegfried does not recognize the files, so the signature is not in the PRONOM database.

Next I run trid against the files. trid works differently than file or siegfried. trid format signatures are created automatically by running heuristic analysis against the files. This means that format signatures created in siegfried may or may not be unique to a specific file format. However, trid can return some information on over 13,000 files, so it's a good sanity check in the development of new signatures.

`trid *`

`TrID/32 - File Identifier v2.24 - (C) 2003-16 By M.Pontello`
`Definitions found:  12974`
`Analyzing...`

`File: 0 00.am`
`100.0% (.AM) Ace Tracker module (12504/2/4)`

Trid identifies the file! For the time being we will ignore this result and continue to develop our signature independent of trid, and we can go back and see if our signature matches the trid signature.

The next step is to examine the files using a hex editor, I am using Okteta.

![](okteta.jpg)










