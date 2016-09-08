Looking for a great digital content delivery system that's easy to use, and that won't lose your stuff?  You found it.
Check out the [[About-Acumen | About]] page for more overview.

Acumen is composed of 3 major parts (not counting the database the software maintains):
1) The indexer (written in Java) that crawls the web directories to find out what's there, and updates or enters info into the mariadb/mysql database
2) The SOLR component (written in Java), which pulls the data out of the database and transforms it into an indexed form it can use for swift retrieval
3) The web access component (written in JavaScript, using Angular), which extracts from the database, refers to the SOLR index, and uses the XSL information to provide the display.


