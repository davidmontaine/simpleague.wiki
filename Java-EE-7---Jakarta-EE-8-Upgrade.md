1. Downloaded and installed AdoptOpenJDK

   https://adoptopenjdk.net

   OpenJDK8U-jdk_x64_windows_hotspot_8u212b03.zip

   set JAVA_HOME and PATH

2. Downloaded and installed Glassfish5

   https://projects.eclipse.org/projects/ee4j.glassfish/downloads

   glassfish-5.1.0.zip

3. When starting Glassfish5 received...
   ```
   WARNING: Could not open/create prefs root node Software\JavaSoft\Prefs at root 0x80000002. Windows RegCreateKeyEx(...) returned error code 5.
   ```
   see: https://github.com/julienvollering/MIAmaxent/issues/1

   regedit

   HKEY_LOCAL_MACHINE\Software\WOW6432Node\JavaSoft\Prefs

4. Changes to my app:

   **pom.xml**
   ```
   <dependency>
       <groupId>javax</groupId>
       <artifactId>javaee-api</artifactId>
       <version>8.0</version>
       <scope>provided</scope>
   </dependency>
   ```
   **web.xml**
   ```
   <web-app version="4.0"
            xmlns="http://xmlns.jcp.org/xml/ns/javaee"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_4_0.xsd">
   ```
   **beans.xml**
   ```           
   <beans version="2.0"
          xmlns="http://xmlns.jcp.org/xml/ns/javaee"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/beans_2_0.xsd"
          bean-discovery-mode="all">
   ```
   **persistence.xml**
   ```
   <persistence version="2.2"
                xmlns="http://xmlns.jcp.org/xml/ns/persistence
                xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence 
                http://xmlns.jcp.org/xml/ns/persistence/persistence_2_2.xsd">
       .
       .
       <property name="eclipselink.target-database" value="MySQL4" />
   ```
   **faces-config.xml**
   ```
   <faces-config version="2.3"
                 xmlns="http://xmlns.jcp.org/xml/ns/javaee"
                 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                 xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-facesconfig_2_3.xsd">
   ```

5. Received the following exceptions related to JSF 2.3:
   ```
   javax.faces.FacesException
	at com.sun.faces.lifecycle.ProcessValidationsPhase.execute(ProcessValidationsPhase.java:61)
	at com.sun.faces.lifecycle.Phase.doPhase(Phase.java:76)
	at com.sun.faces.lifecycle.LifecycleImpl.execute(LifecycleImpl.java:177)
   ```
   see: https://github.com/javaserverfaces/mojarra/issues/4270
   ```             
   package com.simpleague.web;

   import javax.enterprise.context.ApplicationScoped;
   import javax.faces.annotation.FacesConfig;

   @ApplicationScoped
   @FacesConfig(version = FacesConfig.Version.JSF_2_3)
   public class Jsf23Activator {}
   ```
   @Inject in FacesValidator resulted in NullPointerException

   see: https://stackoverflow.com/questions/7665673/how-to-inject-ejb-persistencecontext-inject-autowired-etc-in-facesconve
   ```
   @FacesValidator(value = "MyValidator", managed = true)
   ```
6. Received the following exception trying to connect via SMTPS:
   ```
   javax.mail.MessagingException: Could not connect to SMTP host: smtp.1and1.com, port: 465;
   nested exception is:
         javax.net.ssl.SSLHandshakeException: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
   ```
   Add cert
   ```
   C:\"Program Files"\Git\mingw64\bin\openssl s_client -connect smtp.yourdomain.com:465 -servername smtp.yourdomain.com:465
   (save output to yourdomain.crt)
   keytool -import -alias smtp.yourdomain.com -file yourdomain.crt -keystore cacerts.jks
   ```
7. Received the following exception running integration tests:
   ```
     Exception during lifecycle processing
   org.glassfish.deployment.common.DeploymentException: Error in linking security policy for test -- Inconsistent Module State
           at com.sun.enterprise.security.ee.SecurityUtil.linkPolicyFile(SecurityUtil.java:312)
   ```
   Inconsistent Module State

   see: https://stackoverflow.com/questions/7322476/glassfish-deploymentexception-error-in-linking-security-policy-for

   clear folder: C:\Users\david\glassfish5\glassfish\domains\domain1\generated
