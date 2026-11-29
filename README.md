Este repositorio almacena la configuración centralizada del TP Final.

## Archivos

| Archivo | Contenido |
|---|---|
| application.yml | Dirección de Eureka compartida por los servicios |
| customer-service.yml | Puerto de customer-service: 8081 |
| product-service.yml | Puerto de product-service: 8082 |

Config Server consulta este repositorio remoto utilizando la rama main.
Los servicios de negocio obtienen su configuración al arrancar.

## Código e instrucciones de ejecución

https://github.com/nachof1990/tp-fintech-microservices