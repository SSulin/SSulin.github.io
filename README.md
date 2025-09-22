# Website for Learning from Data Fall 2025

This website is built using  `jemdoc + new design`.
https://github.com/szl2/jemdoc-new-design 

Make sure jemdoc is installed in library path.
e.g. `/usr/local/bin/jemdoc` 


To build the html files:
```
cd jemdoc_files
jemdoc -c mysite.conf -o ../www/ *.jemdoc
```
This writes the static website to the directory `www`


Note:
  - `deploy.sh`, `update.sh`, and `jemdoc_files/run.sh` are server scripts, do not modify. 
