Publish the artifacts to local repository (in ~/.m2) to build ONOS application with maven archetype: 
    
    onos-buck-publish-local

Generate fully compatible ONOS project (run the following command outside $ONOS_ROOT):

    mvn archetype:generate -DarchetypeGroupId=org.onosproject -DarchetypeArtifactId=onos-bundle-archetype

    Define value for property 'groupId': : org.foo    
    Define value for property 'artifactId': : foo-app
    Define value for property 'version':  1.0-SNAPSHOT: :
    Define value for property 'package':  org.foo: : org.foo.app
    Confirm properties configuration:
    groupId: org.foo
    artifactId: foo-app
    version: 1.0-SNAPSHOT
    package: org.foo.app
    Y: :

    [INFO] ----------------------------------------------------------------------------
    [INFO] Using following parameters for creating project from Archetype: onos-bundle-archetype:1.2.0-SNAPSHOT
    [INFO] ----------------------------------------------------------------------------
    [INFO] Parameter: groupId, Value: org.foo
    [INFO] Parameter: artifactId, Value: foo-app
    [INFO] Parameter: version, Value: 1.0-SNAPSHOT
    [INFO] Parameter: package, Value: org.foo.app
    [INFO] Parameter: packageInPathFormat, Value: org/foo/app
    [INFO] Parameter: package, Value: org.foo.app
    [INFO] Parameter: version, Value: 1.0-SNAPSHOT
    [INFO] Parameter: groupId, Value: org.foo
    [INFO] Parameter: artifactId, Value: foo-app
    [INFO] project created from Archetype in dir: /private/tmp/onos-app/foo-app
    [INFO] ------------------------------------------------------------------------
    [INFO] BUILD SUCCESS
    [INFO] ------------------------------------------------------------------------
    [INFO] Total time: 01:54 min
    [INFO] Finished at: 2014-12-03T18:00:55-08:00
    [INFO] Final Memory: 14M/245M
    [INFO] ------------------------------------------------------------------------

    $ cd foo-app
    $ vi pom.xml

    ...    
    <properties>
        <onos.version>1.2.0-SNAPSHOT</onos.version>
        <onos.app.name>org.foo.app</onos.app.name>
        <onos.app.origin>Foo, Inc.</onos.app.origin>
    </properties> 
    ...

Build & install the project:  

    mvn clean install
    onos-app localhost install target/foo-app-1.0-SNAPSHOT.oar

Create a CLI interface:  

    onos-create-app cli org.foo.app foo-app 1.0.0

Rebuild & reinstall the app:

    mvn clean install
    onos-app localhost reinstall org.foo.app target/foo-app-1.0-SNAPSHOT.oar