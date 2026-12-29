### Tue, 29 Dec 2026 10:51:50 +0900
オリジナルeblookからconfig.guess, config.subそのたソースが変更されている。
make一発でaarch64バイナリeblookがMakefileと同じフォルダに生成される。
dependency:
libeb.dylib, *.h
eb.confに記載あり。
Makefileは./configure --with-eb-conf=FILE eb.conf file is FILE [SYSCONFDIR/eb.conf]
で生成。see. configure script, README

オリジナルは
http://openlab.ring.gr.jp/edict/
から辿れる(note: iso2022-jp)
http://openlab.ring.gr.jp/edict/eblook/

### Mon Dec 14 18:03:59 JST 2026
File Encoding
$vi -c":e ++enc=iso2022-jp" README

[eblook(euc-jp)](http://openlab.ring.gr.jp/edict/eblook/eblook.html#SEC13)
[eblook(iso-2022jp)](http://openlab.ring.gr.jp/edict/eblook/)
[Kazuhiro's blog - eblook 1.6.1+media](https://ikazuhiro.s206.xrea.com/staticpages/index.php/eblook)
