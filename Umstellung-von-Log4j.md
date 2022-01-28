Das Open-Source-Softwarepaket Dbat benutzt zurzeit die Komponente log4j Version 1.2.17 der Apache Foundation. Diese Komponente ist zwar von den aktuellen Sicherheitsproblemen in dem neuen log4j V2.5x nicht betroffen, aber die alte V1.2x wird nicht mehr gewartet, und es gibt in dieser Version andere Sicherheitsmängel. Das Softwarepaket Dbat und alle benutzen Unterpakete (common, xtrans) werden deshalb im Februar 2022 auf die neueste Version log4j V2.17 umgestellt.
===Downloads===
* Von der [https://logging.apache.org/log4j/2.x/download.html Apache-Seite]:
** Apache Log4j 2 binary (zip):	apache-log4j-2.17.1-bin.zip mit der Prüfsummendatei apache-log4j-2.17.1-bin.zip.sha512
** Nach dem Download sollte <code>sha512sum apache-log4j-2.17.1-bin.zip</code> zur Zeit die Prüfsumme 60f52940...e87470ac ergeben.
