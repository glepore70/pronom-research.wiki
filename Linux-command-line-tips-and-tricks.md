Install [A Python and Command-Line Interface to Archive.org](https://github.com/jjjake/internetarchive)

ia search --itemlist 'subject:"web"' | parallel --no-notice -j8 'ia download {} --no-directories --glob="*dwg"' ####Search Internet Archive collections for specified subject and download files with the extension specified in glob setting

head -c 16 -q *.am | xxd ####Convert first 16 bytes of each file with the extension .am to text and display them

`sf -multi 256 -coe -log "" * | grep -A5 -B6 UNKNOWN | grep -v "FILE"` #####Runs siegfried against the directory and identifies unknown files (files which siegfried cannot identify)


`sf -multi 256 -coe -log "" * | grep -A5 -B6 UNKNOWN | grep -v "FILE" | grep filename |sed "s/'//g" | rev | cut -c 1-3 | rev | sort | uniq -c | sort -gr | head` ####Find unknown files and sort them by extension with counts of how many of each extension there are

find . -name *.DWG -exec sf '{}' \; ####Find files of specific extension and run siegfried against those files