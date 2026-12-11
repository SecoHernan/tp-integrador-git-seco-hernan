# Entrega del Trabajo Práctico Integrador

## Datos del participante

- Nombre y apellido: Hernán Seco
- Curso: Introducción a Git y Github para la gestión de proyectos virtuales
- Fecha de entrega: 10/12/2026

## Enlaces

- Repositorio de GitHub: https://github.com/SecoHernan/tp-integrador-git-seco-hernan
- Issue: https://github.com/SecoHernan/tp-integrador-git-seco-hernan/issues?q=is%3Aissue+state%3Aclosed 
- Pull request: https://github.com/SecoHernan/tp-integrador-git-seco-hernan/pulls?q=is%3Apr+state%3Aclosed

## Comandos principales utilizados

Comandos utilizados durante el trabajo:

- git init
- git status
- git add aechivo
- git commit -m "mensaje"
- git log --oneline
- git remote add origin DIRECCION
- git remote -v
- git push -u origin main
- git branch
- git switch -c rama
- git merge rama
- git pull

## Descripción del proceso
El proyecto se creó con "git init" dentro de una carpeta local, y se configuró la identidad del autor con "git config".
Se versionó con el ciclo de "git add" y "git commit", revisando el estado con "git status" y el historial con "git log --oneline".
Se trabajó con ramas usando "git switch" y se integraron los cambios con "git merge", resolviendo conflictos cuando aparecieron.
Se conectó el repositorio local con GitHub mediante "git remote add origin" y se publicó con "git push".
Los cambios del remoto se trajeron con "git pull", manteniendo ambos repositorios sincronizados.
Se colaboró mediante un pull request, que fue revisado y fusionado en la rama main.
Se documentó con un README.md con descripción, objetivo, estructura, autor y estado, y con el archivo entrega.md.

## Dificultades encontradas
- Error "fatal: invalid reference: main": la rama inicial se llamaba master. Se resolvió renombrándola con "git branch -M main".
- Conflicto de fusión en conflicto.txt y en hola.txt: dos ramas cambiaron la misma línea. Se resolvió editando el archivo, borrando las marcas de conflicto, y haciendo "git add" y "git commit".
- Error de tipeo en "git log --oneline" (se escribió "online"): se corrigió escribiendo bien la opción.
- Error "pathspec README.md did not match any files": el archivo estaba mal nombrado. Se resolvió renombrándolo con "mv".
- Error "failed to push some refs": GitHub tenía cambios que faltaban en local. Se resolvió con "git pull" y luego "git push".
- Commit con comillas sin cerrar: la terminal quedó esperando. Se salió con Control C y se repitió el comando.


## Reflexión final
Aprender Git y GitHub fue un proceso gradual, que empezó con lo básico: crear un repositorio y guardar cambios con commits. Con la práctica fui incorporando ramas, fusiones y la resolución de conflictos, que al principio me costaron pero entendí mejor al provocarlos a propósito.

Los errores fueron lo que más me enseñó: cada mensaje de Git me ayudó a entender qué había hecho mal. Publicar el proyecto en GitHub y trabajar con pull requests me mostró cómo se colabora en equipos reales. Me llevo un flujo de trabajo claro y la confianza para seguir practicando.

