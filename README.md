# LDAP

- **Autor:** Alexandru
- **Repositorio:** https://github.com/Alexandru1801/LDAP.git

## Objetivo del proyecto

Con este proyecto vamos a desplegar y configurar, mediante Vagrant y VirtualBox, una red privada con tres máquinas virtuales para ofrecer un servicio DNS, un servidor de directorio centralizado OpenLDAP y un servidor web Apache2, configurando la estructura jerárquica del directorio mediante archivos LDIF y restringiendo el acceso al área privada de la web mediante autenticación y autorización por grupos LDAP.

## Herramientas utilizadas

- **GitHub:** Control de versiones y seguimiento de los hitos de configuración mediante commits.
- **Vagrant y VirtualBox:** Creación y gestión de las máquinas virtuales en red privada.
- **OpenLDAP:** Servicio de directorio centralizado para la gestión de usuarios, grupos y autenticación.
- **BIND9:** Servidor DNS para la resolución de nombres en el dominio.
- **Apache2:** Servidor web HTTP con control de acceso centralizado contra LDAP.
- **curl:** Cliente HTTP en línea de comandos para verificar el acceso autorizado y el rechazo de credenciales.

## Instrucciones iniciales de uso

### Requisitos
- Tener instalados **Git**, **VirtualBox** y **Vagrant** en el equipo anfitrión.

### Puesta en marcha
1. Clonar el repositorio y entrar en la carpeta del proyecto: