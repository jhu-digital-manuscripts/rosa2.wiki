## Build rosa

1. Check the `production` profile in the rosa-website modules to set some properties.
1. From the root directory, build with `mvn package -P production`.
1. For some modules like iiif-*-endpoint may which to edit configuration in src/main/resources

## Create archive

Create a book collection and add items to it.

Use command line tool to check that archive is valid.

## Deploy IIIF endpoints

1. Configure application container such as tomcat
1. If your image ids have slashes in them be sure to configure your server to allow them. If you are using a proxy it must pass the original url to the services, not a percent decoded url.
1. Deploy webapps
1. May edit webapp configuration in properties files. (Should be on classpath somewhere.)

## Deploy website

1. Configure application container such as tomcat
1. Ensure that container has compression turned on for xml and javascript
1. Make sure appropriate crossdomain.xml available at root of web server.
     <pre>
     `<?xml version="1.0" encoding="iso-8859-1"?>`
     `<cross-domain-policy>`
       `<allow-access-from domain="*" secure="false" />`
     `</cross-domain-policy>`
     </pre>

1. Edit web.xml of webapps to be configure appropriately. May be done more easily after deployment depending on container
1. Deploy webapps
