# TechRetail - Docker Swarm 

## Descripción
Implementación de un clúster Docker Swarm para una arquitectura de microservicios, permitiendo escalabilidad, alta disponibilidad y balanceo de carga.

## Arquitectura

Servicios implementados:

- Frontend (nginx) → 3 réplicas
- Backend (node) → 2 réplicas
- Base de datos (MySQL) → 1 instancia
- Cache (Redis)
- Visualizador del clúster


## Tecnologías

- Docker
- Docker Swarm
- Nginx
- Node.js
- MySQL
- Redis

## Despliegue

docker swarm init
docker stack deploy -c docker-compose.yml techretail