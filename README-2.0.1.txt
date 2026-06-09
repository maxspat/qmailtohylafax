
Qmail2Fax
-----------------------------------------------------------------------------README---------


I have develop gateway programm for convert Email with attachment of PDF 
file on fax and start send of this with hylafax.

The traslation of call numeber is made with extraction of number on client Email Address

to: fax-0076-782-2xxxxx@fax

Extracted number is: 0076-782-2xxxxx

This system is made with script perl on .qmail-xxxxxx extension of Qmail and is best example
of command script integration with special device ( I have work to Siemens SMS Gateway for 
extract SMS on Email and send this to phisical device Cell-phone on my alert cluster system). 
The easy installation  is made with INSTALL istuction
On TODO list you can find new feature development on progress.

For support is available my Email on Lisp Italian Group

NEWS and Update
-----------------------------
News on: http://sourceforge.net/projects/qmail2hylafax/
       : http://www.mcmax.info

Support
-----------------------------

Bugs ? have difficult to install ? tecnic support is available beetwen:
Email mcmax@lisp.it

Update
-----------------------------
Last Update 10-11-2006


History
----------------------------------------------------------------------------------------------
Update      [10-12-2006] 2.0.1 correction on document for install 
Update      [10-11-2006] 2.0   Update bad conversion for page with Acrobat PDF 7.0
                               on bottom of page the conversione pdf2ps insert long 
                               blank footer and fax is send shift to up with Cut for 
                               half page. This relase require install of "pdftops" and
                               Update of script gateway2fax.pl
Update      [17-07-2005] 1.1   Update security access to script and correct path for stable
			       runing without error. Stable version
Base version[10-05-2003] 1.0a  Made script and test for long time not stable version



Licenze Declaim
----------------------------------------------------------------------------------------------

Reference to GPL Licenze and Common Content Licenze
Usage is free, development arround is free, redistribution is free.

with Regards
Massimo Spataro

Last Update 10-12-2006
