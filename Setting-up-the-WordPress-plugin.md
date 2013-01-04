Once you set up the platform you may want to play with the WordPress plugin. Currently it's very simple, taking the WordPress short-code for an element and spitting it out as a full element. To set up, simply: 

 1. From your WordPress admin go to plugins > add a new plugin. Search for "CASH Music" and you'll see a "CASH Music" plugin authored by CASH Music. (You can also download it here: http://wordpress.org/extend/plugins/cash-music-platform-connection/installation/)
 2. Install the plugin, then activate it. 
 3. Once activated you need to configure it. It's very simple. In your WordPress admin click the plugin menu item in the main navigation. You'll see "CASH Music" listed there. Click that and you'll see a basic setup page for the CASH plugin. Next:
    - Add the email address you use to log in to your CASH admin.
    - Paste in the full path to the main cashmusic.php file for your platform instance — you can find this in your CASH admin at the bottom of the "System settings" page (hover over your email address in the main navigation.)

That's it. 

After that you'll be able to grab the short-code for any element simply by logging into your CASH admin, going to the element page, and copying it from the "Embed it" box at the top of the page.

For WordPress developers, the code for the CASH plugin can be found in the platform repo under /interfaces/wordpress/cashmusic — enjoy!