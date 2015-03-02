Adding platform independent library to the local repository
----------------------------------------------------------
mvn deploy:deploy-file -Durl=file:///home/chavdar/Development/hamProjects/dlinecontroller/repository/ \
                       -DrepositoryId=org.lz1aq \
                       -Dfile=librxtxSerial.jnilib \
                       -DgroupId=org.lz1aq \
                       -DartifactId=rxtx-native-files \
                       -Dversion=2.1.7

