## Setting up Cards Against Oakbank for your own server
Here is a quick and not overly detailed guide for setting up CAO for your server. Make sure you read the notes at the bottom of this page.

### Setting up the DB and Tomcat
1. Install PostgreSQL, OpenJDK, Maven, certbot, Git, PHP, Tomcat7 (and Tomcat7-admin) and Apache (can be swapped for Nginx) on your server.
2. Run `sudo -i -u postgres` to log in to PostgreSQL.
3. Run `createdb cahdb`. You can use a different database name, you will just have to change some settings later.
4. Run `psql template1`, `CREATE USER pyz WITH PASSWORD 'password';` and `GRANT ALL PRIVILEGES ON DATABASE cahdb TO USER pyz;`.
5. Run `nano /etc/tomcat7/tomcat-users.xml` and change the file so that it contains the following (replacing admin and password with better login credentials):

`<tomcat-users>
    <user username="admin" password="password" roles="manager-gui,admin-gui"/>
</tomcat-users>`

6. Save and exit.
7. Go to /var/lib/tomcat7/webapps/ and delete the ROOT folder.

### Setting up the source files
1. Clone this repo with `git clone https://github.com/Benji-Collins/CardsAgainstOakbank.git`. I recommend you do this in the /var/www/ folder. 
2. Go to [ajanata's repo](https://github.com/ajanata/PretendYoureXyzzy) and download build.properties.example to the same folder.

### Editing the project
1. I recommend you use [the Eclipse IDE](https://www.eclipse.org/downloads/packages/release/kepler/sr2/eclipse-ide-java-ee-developers) as it has been tested to work with this project.
2. Edit build.properties.example and update the following values:
* `pyx.id_code_salt=` should be a random string of characters.
* `pyx.admin_addrs=` should be 127.0.0.1 or your IP address if you are just testing things.
* `pyx.banned_nicks=` is a list of banned nicknames. Completely optional.
* `hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect`.
* `hibernate.driver_class=org.postgresql.Driver`.
* `hibernate.url=jdbc:postgresql://localhost/cahdb`. Change `cahdb` to whatever you named your database. Comment out (#) the sqlite section of values directly below these past 3.
* `hibernate.username=pyx`
* `hibernate.password=` your password from before.
Other values can be changed to suit your server.
3. Change the files in /WebContent/ to suit what you want your game to look like. These are mostly just HTML.
4. Change the values in pom.xml if you know what you're doing.

### Building
1. As root, run `psql -h localhost -d cahdb -U pyx -f cah_cards.sql`. This will install all the CAH cards. Change `cahdb` to your database name. You will be asked for the password for the pyx account. There may be 2 errors that occur, these can be ignored.
2. Go to the root folder of CardsAgainstOakbank (you should have already been there) and run `mvn clean package war:war -Dmaven.buildNumber.doCheck=false -Dmaven.buildNumber.doUpdate=false`. This should create a folder called 'target' and place the ROOT.war (and other files) in it.

### Deploying the WAR file
1. Go to http://localhost:8080/manager/admin and find where it says "Deploy directory or WAR file located on server". Enter these values:

`Context Path:` `/`

`XML Configuration file URL:`

`WAR or Directory URL:` `path_to_folder/CardsAgainstOakbank/target/ROOT.war`

2. Click `Deploy`. Once this is done, the game should be available at http://server_IP:8080/.

### Setting up Apache
1. To access your game from a proper URL, and from regular web ports, you need to configure Apache. Run `cd /etc/apache2/sites-available/`.
2. Create a new virtual host by running `nano cao.conf`. You can use a different name if you wish. Copy the contents of [this example](https://gist.github.com/Benji-Collins/d79cda6293de551175cae1cd12e66c94) and put it in your virtual host, changing the email address and server name.
3. Save and exit.
4. Run `a2ensite cao` to activate the site. If you wish to enable SSL (recommended), go to step 5. If not, skip to step 6.
5. Run `certbot` and select your URL when prompted. Choose 'Redirect' when prompted.
6. Run `service apache2 restart` to finalise the changes. If you have your URL pointed to your server's IP address, it should now load your install of Cards Against Oakbank.

---

This guide is intended to be exactly that, a guide. You are quite likely to have to change some things to get them to work. If you have any issues, I recommend you ask about them [here](https://github.com/ajanata/PretendYoureXyzzy/issues).

---
**Note:** Don't share your .WAR file as it contains the logins for your postgresql account. People could potentially do nasty stuff with this info.

**Note:** Don't keep your `pyx.admin_addrs=` values to anything other than localhost for too long, especially if you don't have a static IP at home. Accessing your site from an IP in that list gives you admin privileges, which allows you to edit card decks among other things.
