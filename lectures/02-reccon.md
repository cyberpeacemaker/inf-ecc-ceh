#
- passive (OSINT), Active [DNS interrogation, scanning, enumeration]
- SearchSploit, Exploit-DB [Google Hacking Database]

lynx --dump "http://www.google.com/search?q=site:eccouncil.org+filetype:pdf" | grep "http" | cut -d "=" -f2 | grep -o "http[^&]*" > recon1.txt