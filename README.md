# Ansible Lab

## Objetivo
Este laboratorio tiene como objetivo practicar el uso de Ansible para la automatización de tareas en servidores Docker. Se crean dos contenedores Ubuntu y se ejecuta un playbook que recolecta información del sistema, crea directorios y archivos, y demuestra el uso de módulos básicos de Ansible como `debug`, `file`, `copy` y `loop`, además de condicionales (`when`).

## Prerrequisitos
- Docker
- Ansible
- Python 3

## Comandos para iniciar los contenedores
```bash
cd ansible-lab
docker compose up -d
```

## Comando para ejecutar el playbook
```bash
ansible-playbook -i inventory.ini playbook.yml
```
