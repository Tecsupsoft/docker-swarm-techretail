# TechRetail - Docker Swarm

## Descripción
Implementación de un clúster Docker Swarm para una arquitectura de microservicios.

## Servicios
- Frontend (nginx)
- Backend (node)
- Base de datos (mysql)
- Cache (redis)
- Visualizer

## Tecnologías
- Docker
- Docker Swarm

## Comandos principales

docker swarm init
docker stack deploy -c docker-compose.yml techretail
docker service scale techretail_frontend=5