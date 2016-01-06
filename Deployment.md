## Build rosa

* Check the `production` profile in the rosa-website modules to set some properties.
* From the root directory, build with `mvn package -P production`.

## Create archive

Create a book collection and add items to it.

Use command line tool to check that archive is valid.

## Deploy IIIF endpoints

* Configure application container such as tomcat

## Deploy website

* Configure application container such as tomcat
* Make sure appropriate crossdomain.xml available

     <pre>
     `<?xml version="1.0" encoding="iso-8859-1"?>`
     `<cross-domain-policy>`
       `<allow-access-from domain="*" secure="false" />`
     `</cross-domain-policy>`
     </pre>

* Edit web.xml of webapps to be configure appropriately
**
* Deploy webapps
