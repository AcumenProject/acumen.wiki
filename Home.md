Looking for a great digital content delivery system that's easy to use, and that won't lose your stuff?  You found it.
Check out the [[About | About-Acumen]] page for more overview.

Acumen is composed of 3 major parts (not counting the [database](https://github.com/AcumenProject/acumen/blob/b01194e1f8d9b77c599472897be63c8d872865d8/inc/database/mysql.sql) the software maintains):

1) The [indexer](https://github.com/AcumenProject/acumen-indexer) (written in Java) that crawls the web directories to find out what's there, and updates or enters info into the mariadb/mysql database. We install this in /home/acumen in our SUSE system.

2) The [SOLR](https://github.com/AcumenProject/acumen-solr) component (written in Java), which pulls the data out of the database and transforms it into an indexed form it can use for swift retrieval.  We install this in /srv/solr/.

3) The [web access component](https://github.com/AcumenProject/acumen-ui) (written in JavaScript, using Angular), which extracts from the database, refers to the SOLR index, and uses the [XSL information | https://github.com/AcumenProject/acumen-xsl] to provide the display. We install this in /srv/www/htdocs/acumen/ .


There's also a back-end [API](https://github.com/AcumenProject/acumen-api) which can come in handy... but that's just icing on the cake.


