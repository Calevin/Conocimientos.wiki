## Ejemplo
```Dockerfile
# Define una "stage" o fase llamada builder accesible para la siguiente fase
FROM node:12 AS builder

# copiamos solo los archivos necesarios
COPY ["package.json", "package-lock.json", "/usr/src/"]

WORKDIR /usr/src
# Instalamos solo las dependencias para Prod definidas en package.json
RUN npm install --only=production

COPY [".", "/usr/src/"]
# instalamos dependencias de desarrollo
RUN npm install --only=development

# Corremos los tests (esta imagen existe solo para esto)
RUN npm run test

# Nueva imagen (para prod)
FROM node:12

COPY ["package.json", "package-lock.json", "/usr/src/"]

WORKDIR /usr/src
# instar las dependencias de PROD
RUN npm install --only=production

# Copiar el archivo de la imagen anterior.
# ! De cada stage se reutilizan las capas que son iguales.
# ! Se re utilizara la capa RUN npm install --only=production
COPY --from=builder ["/usr/src/index.js", "/usr/src/"]

# Exponer puerto
EXPOSE 3000

CMD ["node", "index.js"]
```
NOTA: En tiempo de build en caso de que algún paso falle, el build se detendrá por completo.

## Links
[Construcción de imágenes Docker en múltiples etapas](https://serrodcal.medium.com/construcci%C3%B3n-de-im%C3%A1genes-docker-en-m%C3%BAltiples-etapas-7933179a3e1f)

[Advanced Dockerfiles: Faster Builds and Smaller Images Using BuildKit and Multistage Builds](https://www.docker.com/blog/advanced-dockerfiles-faster-builds-and-smaller-images-using-buildkit-and-multistage-builds/)