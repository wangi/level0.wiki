Setup notes:

* Replace OSM references with OGF, and then commit those changes to the repository
 * sed -i 's^https://www.openstreetmap.org/oauth/^https://opengeofiction.net/oauth/^' */*.php
 * sed -i 's^https://api.openstreetmap.org/api/0.6/^https://opengeofiction.net/api/0.6/^' */*.php
 * sed -i 's^https://www.openstreetmap.org/oauth/^https://opengeofiction.net/oauth/^' */*.php
 * sed -i 's^https://www.openstreetmap.org/changeset/^https://opengeofiction.net/changeset/^' */*.php
 * sed -i 's^https://{s}.tile.openstreetmap.org/^https://tile.opengeofiction.net/^' */*.php
 * sed -i 's^https://www.openstreetmap.org">OpenStreetMap^https://opengeofiction.net">OpenGeofiction.net^' */*.php
* Install packages:
 * sudo apt install php libapache2-mod-php
 * sudo apt install php-xml
 * sudo apt install php-oauth
