# SAML Configuration

idp.metadata.file=/usr/local/tomcat/webapps/ROOT/WEB-INF/conf/metadata/idp-metadata.xml

sp.metadata.file=/usr/local/tomcat/webapps/ROOT/WEB-INF/conf/metadata/sso-moheri-metadata.xml

  

sp.provider.name=https://sso.moheri.gov.om/serviceprovider

idp.provider.name=bolton.om

  

jks.location=/usr/local/tomcat/webapps/ROOT/WEB-INF/conf/pki-keystore.jks

jks.sign.key.alias=idp-moheri-prod-alias

jks.sign.key.alias.id=idp-moheri-prod-alias

jks.password=og\\\\#}sj4t6=T[4W:c

jks.sign.key.alias.pwd=og\\\\#}sj4t6=T[4W:c

  

do.force.authn = false

authn.contexts = urn:oasis:names:tc:SAML:2.0:ac:classes:SmartcardPKI

  

# Application Configuration

app.base.url=https://sso.moheri.gov.om

app.session.timeout=30

  

# PDF Signing Configuration

pdf.template.file=/usr/local/tomcat/conf/pdftemplate.pdf

  

# SSO Popup Configuration

# comment out the following line to disable popup. This will help make the SSO experience more seamless

# sso.popup=window

sso.popup.width=800

sso.popup.height=600

  

# secret keys for encryption and signing

# encryption key must be at least 16 characters long

key.id.encryption=2015;[pnuLIT)xebRodeQxuery

key.param.signing=abcd

  

# Environment Configuration

# comment out the following line to disable debug mode

evn.debug=true

  

# Security Configuration

# Enable this only in production environment

security.headers.enabled=true