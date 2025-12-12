# MinIO + Asterisk --- Servindo Gravações via S3 Storage

Este documento explica como instalar e configurar o **MinIO** em uma VPS
que já possui o **Asterisk** instalado, de modo que as gravações feitas
pelo Asterisk possam ser servidas através de uma API compatível com S3.

O objetivo é:   
- Manter as gravações no mesmo local onde o Asterisk
salva.   
- Expor essa pasta como um "bucket" no MinIO.  
- Permitir acesso programático (via SDK S3) ou via interface web.  
  
------------------------------------------------------------------------

## 📌 1. Pré-requisitos

-   Docker e Docker Compose instalados.

-   VPS rodando Linux (Ubuntu, Debian ou CentOS).

-   Asterisk já gravando áudios em uma pasta, como por exemplo:

        /var/spool/asterisk/monitor

-   Permissão para criar arquivos e diretórios em:

        /opt/minio

## 📁 2. Escolher a pasta das gravações

Verifique onde o Asterisk está salvando os arquivos. Normalmente é:

    /var/spool/asterisk/monitor

Essa pasta será montada diretamente no MinIO, garantindo que os áudios
fiquem disponíveis como objetos S3.

------------------------------------------------------------------------

## 📦 3. Criar diretório do MinIO

``` bash
mkdir -p /opt/minio
```

------------------------------------------------------------------------

## 🐳 4. Criar o arquivo `docker-compose.yml`

``` bash
nano /opt/minio/docker-compose.yml
```

Conteúdo:

``` yaml
version: '3.8'

services:
  minio:
    image: quay.io/minio/minio
    container_name: minio
    restart: unless-stopped
    ports:
      - "9000:9000"
      - "9001:9001"
    environment:
      MINIO_ROOT_USER: admin
      MINIO_ROOT_PASSWORD: ...
    volumes:
      - /var/spool/asterisk/monitor:/data
    command: server /data --console-address ":9001"
```
> Preencha um password
------------------------------------------------------------------------

## ▶️ 5. Subir o MinIO

``` bash
cd /opt/minio
docker compose up -d
```

------------------------------------------------------------------------

## 🌐 6. Acessar o painel do MinIO

    http://IP_DA_VPS:9001

Login: - Usuário: **admin** - Senha: **...**  

> Use o mesmo password preechido nos passos anteriores
------------------------------------------------------------------------

## 🪣 7. Criar o bucket das gravações

1.  Abrir o painel.
2.  Ir em **Buckets**.
3.  Criar um bucket chamado `gravacoes`.

------------------------------------------------------------------------

## 🔑 8. Criar usuário de acesso

1.  Ir em **Identity → Users**.
2.  Criar um usuário com `access key` e `secret key`.
3.  Aplicar política `readwrite`.

------------------------------------------------------------------------

## 📡 9. Exemplo de uso via Node.js

``` js
import { S3Client, GetObjectCommand } from "@aws-sdk/client-s3";

const client = new S3Client({
  endpoint: "http://IP_DA_VPS:9000",
  region: "us-east-1",
  credentials: {
    accessKeyId: "SEU_USER",
    secretAccessKey: "SEU_SECRET"
  },
  forcePathStyle: true
});
```

------------------------------------------------------------------------

## ✔️ 10. Atualizar MinIO

``` bash
cd /opt/minio
docker compose pull
docker compose down
docker compose up -d
```

------------------------------------------------------------------------
