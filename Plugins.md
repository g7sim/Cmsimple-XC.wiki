For Cmsimple XH exists numerous plugins, also for older versions, which may not be compatible with newer versions.. 

* A common problem is the correct **short_open_tags = Off** in the php.ini (instead of false short_open_tags = On which may cause several errors) 

short_open_tag = On --- isn't directly a security risk in the sense that it opens a specific vulnerability that attackers can exploit. It's simply an alternative syntax for starting PHP code blocks (<? instead of <?php).

The real risks and disadvantages lie elsewhere: Conflicts with XML: The main problem is that the XML declaration () also begins with <?. If short_open_tag is enabled and PHP processes a file containing such an XML declaration (e.g., in templates, configuration files, or when directly outputting XML), PHP will attempt to interpret it as PHP code. This almost always results in a parse error and can render the application unusable.

Portability: Code that uses <? only works on servers where short_open_tag is explicitly enabled.

The official PHP documentation and the general developer community strongly recommend using the full <?php tags. The use of short tags is considered deprecated and should be avoided.
A common problem is the short_open_tags = Off (instead of false short_open_tags = On )