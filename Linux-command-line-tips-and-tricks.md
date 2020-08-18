Here's a great one liner for the Linux command line:

`strings  --radix=d -n 4 * | sort | uniq -c| sort -gr | head`

When run in a directory of test files, this command extracts all common text longer than 4 characters, sorts it and lists out which string occurs the most at any location. For example, in a directory with 10 pdb files (Plucker ebooks), it returns:
<pre>
`     10      60 DataPlkr
      2 3622984 rgdedougou
      2 3622973 untains
      2 3622952 Tanzania
      2 3622909 naturepark.com
      2 3622903 ww.c
      2 3622885 xs/africa/
      2 3622844 image:Fish_River_Canyon.jpg.htm
      2 3622814 pRecre
      2 3622807 0Touri`
</pre>
So we can conclude that the letters "DataPlkr" at offset 60 are a unique identifier for this file format!


Install [A Python and Command-Line Interface to Archive.org](https://github.com/jjjake/internetarchive)

* Search Internet Archive collections for specified subject and download files with the extension specified in glob setting

`ia search --itemlist 'subject:"web"' | parallel --no-notice -j8 'ia download {} --no-directories --glob="*dwg"' `

* Search Internet Archive by format and return files matching .rm

`ia search 'format:"Real Media" collection:*' --itemlist | parallel -j8 'ia download {} --glob="*.rm"' `

* Convert first 16 bytes of each file with the extension .am to text and display them

`head -c 16 -q *.am | xxd `

* Runs siegfried against the directory and identifies unknown files (files which siegfried cannot identify)

`sf -multi 256 -coe -log "" * | grep -A5 -B6 UNKNOWN | grep -v "FILE"` 

* Find unknown files and sort them by extension with counts of how many of each extension there are

`sf -multi 256 -coe -log "" * | grep -A5 -B6 UNKNOWN | grep -v "FILE" | grep filename |sed "s/'//g" | rev | cut -c 1-3 | rev | sort | uniq -c | sort -gr | head` 

* Find files of specific extension and run siegfried against those files. 

`find . -name *.DWG -exec sf '{}' \; `
