# opengeosgb-deploy

Implantação do [OpenGeoSGB](https://github.com/nds-cprm/opengeosgb) (GeoNode do SGB) a partir das imagens publicadas no GHCR, sem build local.

## Estrutura

```
compose/
├── docker-compose.yml   # stack completo, só com imagens publicadas
├── django/uwsgi.ini     # uwsgi.ini do Django, montado como config sobre o da imagem
├── .env.example         # exemplo do .env (de dev), com segredos em branco
└── .env                 # variáveis do ambiente (não versionado)
```

## Imagens

| Serviço | Imagem | Versão (variável do `.env`) |
|---|---|---|
| django, celery | `ghcr.io/nds-cprm/opengeosgb-geonode` | `OPENGEOSGB_VERSION` (obrigatória) |
| nginx | `ghcr.io/nds-cprm/opengeosgb-nginx` | `NGINX_BASE_IMAGE_VERSION` |
| geoserver | `ghcr.io/nds-cprm/opengeosgb-geoserver` | `GEOSERVER_BASE_IMAGE_VERSION` |
| db | `ghcr.io/nds-cprm/opengeosgb-postgis` | `POSTGRES_BASE_IMAGE_VERSION`-`POSTGIS_BASE_IMAGE_VERSION` |
| letsencrypt | `ghcr.io/nds-cprm/opengeosgb-letsencrypt` | `LETSENCRYPT_BASE_IMAGE_VERSION` |

Redis, memcached e o mailserver de depuração usam imagens oficiais do Docker Hub.

## Uso

O compose lê o arquivo `.env` do próprio diretório, que não faz parte do repositório. Crie-o a partir do `.env.example` (preencha os segredos em branco: senhas, `SECRET_KEY` e `OAUTH2_CLIENT_SECRET`; ajuste hosts e URLs). A referência de todas as variáveis é o `.env.sample` do repositório `opengeosgb`.

```bash
cd compose
cp .env.example .env     # e edite o .env
docker compose pull
docker compose up -d
docker compose logs -f django celery
```

Requer Docker Compose v2 (ou `podman compose`). Para atualizar, troque a versão no `.env`, rode `pull` e `up -d`.

## Características do stack

- **Sem root e somente leitura:** todos os serviços rodam sem root, com `read_only: true`, e só gravam em volumes e tmpfs.
- **Portas:** só o nginx publica (`HTTP_PORT` e `HTTPS_PORT`). Django, GeoServer, banco e SMTP ficam só na rede interna.
- **Recursos:** `mem_limit` e `cpus` fixos no compose, dimensionados para uma VM de 16 vCPU e 32 GB (limites de memória somam 29,8 GB). Ajuste no compose se a máquina for outra.
- **uWSGI:** `django/uwsgi.ini` limita a 24 processos. Mudou? Edite o arquivo e rode `docker compose up -d django`.
- **Letsencrypt:** desligado (`replicas: 0`). Para usar, troque para 1 e defina `LETSENCRYPT_MODE`.
- **E-mail:** o `mailserver` só registra mensagens no log. Para envio real, aponte `DJANGO_EMAIL_HOST` para um SMTP e remova o serviço.
- **Logs:** rotação de 5 arquivos de 10 MB por container.

## Cuidados

- O `.env` tem credenciais reais e não deve ser versionado.
- O volume do banco precisa ter sido criado com a mesma versão major do PostgreSQL da imagem (`17`); volumes do PG 15 exigem migração por dump e restore.
- Dois stacks não sobem juntos no mesmo host com as mesmas portas 80/443.

Mais detalhes (proxy reverso, banco, versões e publicação) estão na documentação do repositório `opengeosgb`.
