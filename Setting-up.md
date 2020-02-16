To use OptiPerl you need a distribution of [Perl](https://en.wikipedia.org/wiki/Perl#Perl_5) for Windows. Most perl distributions will work fine.

If you first loaded OptiPerl and you had perl installed, then OptiPerl should have already found it.

If you do not have perl installed yet then:

1) Download perl:

Version 5.30 or above should work. We recommend downloading from <http://strawberryperl.com/>.

Note that for plug-ins and the regular expression tester to work, OptiPerl needs perl 5.6. If this functionality is not required, then any latest version should work fine.

2) Follow the instructions on the same page to install.

3) When you load OptiPerl, it should find it. If you get an error message that perl was not found, go to menu Tools / Options / Perl section and change to the location of perl.exe according to were you installed, for example `c:\perl\bin\perl.exe`

4) You are ready! If you are new to CGI Perl programming, read more in [[Basic stuff]].

![icon_idea](icon_idea.gif) OptiPerl has an internal server to help developing CGI scripts, but also supports third party servers like [[apache|Using-Apache]]. You can also use [[mySQL]]. There are also some user tools set up for [[CVS]].

