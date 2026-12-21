
# AgendaTurnos

Proyecto de DevOps para la Unidad 3 de IACC.

## Descripción
Página web simulada de atención médica que muestra especialidades,
horarios, un formulario demostrativo y el estado del servicio.

## Tecnologías
- HTML y CSS
- Nginx
- Docker y Docker Compose
- GitHub Actions

## Requisitos
- Docker Desktop instalado y funcionando
- Git para descargar el proyecto

## Ejecución local
1. Descargar o clonar el repositorio.
2. Abrir la carpeta del proyecto.
3. Validar la configuración:
   docker compose config -q
4. Iniciar el servicio:
   docker compose up -d --build
5. Revisar el estado:
   docker compose ps

## Verificación
- Página: http://localhost:8080
- Estado: http://localhost:8080/verificacion.html

## Monitoreo
- docker logs agendaturnos
- docker stats --no-stream agendaturnos

## Detención
docker compose down

## Seguridad
El formulario es demostrativo y no almacena datos.
No se utilizan credenciales ni información personal real.

## Automatización
GitHub Actions ejecuta build, test y deploy.
El despliegue se realiza únicamente en la rama main
y utiliza un entorno temporal de GitHub.

## Comprobaciones del proyecto

El servicio incluye una página de verificación para revisar
su disponibilidad y un pipeline de GitHub Actions que
automatiza la construcción, las pruebas y el despliegue.