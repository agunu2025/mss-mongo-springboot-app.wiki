docker volume create -d ex: docker volume create -d local mongobkp #How to mount volume with docker container? docker run -d -v : --network ex: Diff network docker run -d --name mongo -e MONGO_INITDB_ROOT_USERNAME=devdb -e MONGO_INITDB_ROOT_PASSWORD=devdb123 mongo

docker run -d -p 8080:8080 -e MONGO_DB_USERNAME=devdb -e MONGO_DB_HOSTNAME= mongo -e MONGO_DB_PASSWORD=devdb123 --name agunuapp agunu2025/mss-mongodb-app:1

#The same network docker run -d --name mongo -e MONGO_INITDB_ROOT_USERNAME=devdb -e MONGO_INITDB_ROOT_PASSWORD=devdb@123 --network mss-network mongo

docker run -d -e MONGO_DB_USERNAME=devdb -e MONGO_DB_HOSTNAME=mongo -e MONGO_DB_PASSWORD=devdb@123 -p 8080:8080 --name agunuapp --network mss-network agunu2025/mss-mongodb-app:1