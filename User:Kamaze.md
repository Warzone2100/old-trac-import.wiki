
## Alternative to Inyoka

**Auth backends:**

 * phpBB3 as auth backend. Means bridge Drupal and Trac against the phpBB3.
  * Pro: Modules/Addons do already exist.
  * Con: A bit weired and unflexible, hard-wired to the phpBB.
 * Using LDAP
  * Pro: Central user management, Drupal / phpBB3 / Trac have modules to auth against LDAP.
  * Con: Unknown how well synchronization between profiles works.

----

 * http://wz2100.net/

(Drupal) Main site. News, downloads, etc...

 * http://docs.wz2100.net/

(Custom) Lav's docs project.

 * http://forums.wz2100.net/

(phpBB3) Forums.

 * http://kb.wz2100.net/

(Trac) (wiki, repo-browser, bugs)

 * http://search.wz2100.net/

(Drupal) Site wide search using a pre-adjusted google form. ([like that](http://www.gamedev.net/community/forums/search.asp)) Also make that form selective.

----

**Unsure about that:**

 * http://vault.wz2100.net/

(Drupal) Listing about mods, maps with rating possibility.

 * http://account.wz2100.net/

(Drupal) Place where people create and maintain their side-wide account. (Password- / E-Mail-change)

 * http://users.wz2100.net/

(Custom/Drupal) User profiles like this sheme http://users.wz2100.net/<username> since we have multiple pages it would be quite good to maintain one central user profile page.

----

**Redirects:**

 * developer.wz2100.net/$ -> kb.wz2100.net/$ (301: Redirect permanent)
 * wiki.wz2100.net/$ -> kb.wz2100.net/wiki/$ (301: Redirect permanent)
 * forum.wz2100.net/$ -> forums.wz2100.net/$ (301: Redirect permanent)

----

**Problems:**

 * Single-Sign-On-Session is afaik not possible. Users have to login at each section seperatly (with the same username/password, tough)
 * Keeping profile information in sync seems to become a difficult task.
