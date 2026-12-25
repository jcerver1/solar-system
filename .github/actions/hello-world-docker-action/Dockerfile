# Container image that runs your code
FROM alpine:3.10

# Copies your code file from your action repository to the filesystem path `/` of the container
# Es decir copiamos el script que queremos sea ejecutado en nuestro container
COPY entrypoint.sh /entrypoint.sh

#damos permisos de ejecucion al script
RUN chmod +x /entrypoint.sh

#lo anterior de permisosTambién es válido hacerlo en una sola instrucción con COPY 
# COPY --chmod=755 entrypoint.sh /entrypoint.sh

# Code file to execute when the docker container starts up (`entrypoint.sh`)
# comando para ejecutar el script
ENTRYPOINT ["/entrypoint.sh"]