For installation just unzip the cmsimple-xc zip-file into a directory of Your harddisk and load it up with an ftp client like _[filezilla portable](https://portableapps.com/downloading/?a=FileZillaPortable&s=s&p=&d=pa&n=FileZilla%20Client%20Portable&f=FileZillaPortable_3.69.3.paf.exe) into a subdirectory of Your webroot(please do not use the built in linux-zip! --- of course the plesk-unzip in the plesk-filemanager will function).  

If You want real security, then You should have the CMS behind a WAF (like mod-security) and evtl. fail2ban (as in a vserver with plesk) and add a CSP (Content Security Policy) to the htaccess.

Next put a domain on the installation-directory --- and that was it. Cmsimple XC ist ready - the login-password is "test". 

You should ofter login fill in under "settings" 
* **twice Your email** (otherwise no email mask will appear and You cannot change the password online)
* The standard editor is Ckeditor 4 : You can change to tinymce4 or tinymce5 ( all of them have several choosable profiles - under plugins :...)
* Then You should set FontAwesome(FA 5.13) to auto and jquery to auto as well !!! - version 3.60 ist most reliable and fast
* --  AND SAVE settings
* **Change the password now** under "password" and save - You will be logged out after saving.
* --
* If You use https, then please change "line 50 of userfuncs.php":https://github.com/g7sim/cmsimple-XH-CL/blob/master/cmsimple/userfuncs.php from http://"; to https://"; (not necessary in the newest versions)

* Now Cmsimple XC is ready. Enjoy!

#### New Email-Problems
There has been a common problem with insecure emails for some time now. Many providers have therefore introduced security features like DMARC and do not tolerate PHP mail that obfuscates the sender. If emails aren't arriving, you should install the [PHPmail plugin](There has been a problem with insecure emails for some time now. Many providers have therefore introduced security features like DMARC and do not tolerate PHP mail that obfuscates the sender. If emails aren't arriving, you should install and configure the new [PHPmail plugin](https://github.com/g7sim/phpmailer_xh-25). To do this, you'll need to create SMTP entries (user, password) in the plugin (accessible at the top of the IDE bar). 

Cmsimple XC is a flat-file Cms, which stores textdata in a special html-file. You can make a backup of content.htm in the menu but also a full-backup (after login) with ....yourdomain.com/backup. 
After a while You will find the backup-file in the userfiles-directory (top of cms -> files).

#### Watch License GPL-3 
For Opensource Cmsimple was GPL-3. Otherwise You should have a powered by link to cmsimple.org** or to the wikipedia article. Peter Harteg stopped developing the original 'CMSimple' in 2012. In 2012, based on the 'CMSimple_XH 1.5.3' code, Gert Ebersbach releases his beta version of Fork 'CMSimpleCoAuthors', which is later renamed 'CMSimpleSubsites'. Gert Ebersbach bought the rights to the brand and renamed CMSimpleSubsites to 'CMSimple 4.0'.  
Gert Ebersbach said to me in a mail that he tolerates the use of XH as long as the installer doesnt take a fee for the Cms. 
* The backlink to cmsimple.org  doesnt help him much, because his version is incompatible with XH. Also the ide is a bit "old". You can test his version and see what i mean. 
* I don't know how the courts view the licensing situation regarding the XH and XC versions, which have little to do with Cmsimple 4.0 in terms of code. Also, the annoying feature that caused Cmsimple to automatically create a new page when inserting an <h1..to -- h5> was removed from XH, which Mr. Ebersbach took over. However, Mr. Ebersbach apparently sued the XH developers years ago.
* In the XH forum, one user said he had to "force" his customers to use Xmsimple XH. The shop plugin is also barely selling, as customers prefer the security of "Trusted Shops."  
There are modern paid alternatives like Kirby and free alternatives like [Typesetter CMS](https://github.com/gtbu/Typesetter5-Versions-Themes-Plugins).
