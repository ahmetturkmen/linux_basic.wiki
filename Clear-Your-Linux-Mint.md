****Clear the thumbnail cache

 Mint automatically creates a thumbnail, for viewing in the file manager. It stores those thumbnails in a hidden directory in your user account (names of hidden directories and hidden files start with a dot, like .cache or .bash_history. The dot makes them hidden).

Over time, the number of thumbnails can increase a lot, up to 512 MB. Moreover, the thumbnail cache will eventually contain many superfluous thumbnails of pictures that don't exist anymore. By default, only thumbnails older than six months will be deleted.

The quickest way to get rid of them is to use the terminal:

Launch a terminal window.
(You can launch a terminal window like this: *Click*)

Type (use copy/paste to avoid errors; this is one line):

rm -v -f ~/.cache/thumbnails/*/*.png ~/.thumbnails/*/*.png

Press Enter.

Followed by (this is one line, use copy/paste to avoid typo's):

rm -v -f ~/.cache/thumbnails/*/*/*.png ~/.thumbnails/*/*/*.png

Press Enter.

Note: this will probably affect the thumbnails on your desktop as well; in that case it should suffice to simply refresh your desktop (or log out and in again), which will create them anew.

Repeat the above in each user account.

Do you wish to change the settings for thumbnails, so that their maximum size and age are reduced? Then proceed like this (only tested in Cinnamon yet):

First install dconf-editor. In the terminal:

sudo apt-get install dconf-editor

Press Enter. Your password will remain entirely invisible, not even dots will show when you type it, that's normal. Press Enter again.

Then in the terminal:

dconf-editor

Press Enter.

Click your way to: org - gnome - desktop - thumbnail-cache

Click once on maximum-age and set it to 30 (for example, if you want 30 days as maximum age).

Then click once on maximum-size and set it to 50 (for example, if you want 50 MB as maximum size). Repeat this in each user account. That way, you won't have to pay attention to the disk space of the thumbnails anymore.