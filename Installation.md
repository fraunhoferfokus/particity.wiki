# Installation

The following steps describe how to get the system up and running.

## Prerequisites:

 - JDK 1.8.xy (http://www.oracle.com/technetwork/java/javase/downloads/index.html)
 - Liferay Portal 6.2CE GA4 (https://www.liferay.com/de/downloads/liferay-portal/available-releases) located at LIFERAY_HOME
 - (optional for Liferay) RDBMS of your choice, e.g. MySQL, Oracle, Postgres, etc.
 - (optional for building) Maven 3.x (http://maven.apache.org/download.html)
 - Project sources located at PARTICITY_SUITE
 - **Accept the [OSM usage policy](https://wiki.openstreetmap.org/wiki/Tile.openstreetmap.org/Usage_policy) regarding OSM titles. If you don't meet the requirements, you'll need to provide and specify the title provider accordingly.**
 We're looking forward to get this configuration done in the frontend in one of our next releases. Stay tuned!
 

## Build (optional):

If for some reason you are required to build from the sources, run the following in PARTICITY_SUITE:

    mvn clean package

The resulting binaries can be found as WARs in the various submodules at PARTICITY_SUITE/module/target
To additionally build the site documentation, do 

    mvn jxr:jxr site site:stage


with the results at PARTICITY_SUITE/target/staging
  
## Setup:

 - Start the liferay portal and configure settings according to your needs. At install-time optionally provide details about your data storage. A detailed guide regarding setup and use of Liferay can be found in [the official documentation](https://www.liferay.com/de/documentation/liferay-portal/6.2/user-guide). 
 - Copy all binaries/WARs to LIFERAY_HOME/deploy
 - Grab a coffee
 - Login as portal administrator (User: admin@particity.de Password: test)

## Configuration: 

 1. Configure your portal to allow login via E-Mail/Password and add "Engagement Organisation" to the default roles a newly created user gets assigned to

 2. Add content to the welcome site and reference the search (/suche), the newletter registration (/register/user), the organisation registration (/register/organisation), optionally add the portlet providing a summary of the 3 latest entries.

 4. Add a user with the role "Engagement Administration" (or supply the role to your default on-site administrator)

 5. Add a user with the role "Engagement Verwaltung" (or supply the role to your default on-site administrator) 

 6. Login as user with the role "Engagement Administrator" and add content to the basic data-lists for search, services, countries and work-times

 7. Login as user with the role "Engagement Verwaltung" and and use the Configuration to tweak basic aspects of your site

 8. Done.