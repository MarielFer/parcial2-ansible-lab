# Ansible Lab - Examen

## Objetivo
Crear un laboratorio con dos servidores Linux utilizando Docker y administrarlos con Ansible,
automatizando tareas como mostrar información del sistema, crear directorios y archivos.

## Comandos para iniciar los contenedores
\`\`\`bash
docker compose up -d
docker ps
\`\`\`

## Comando para ejecutar el playbook
\`\`\`bash
ansible-playbook -i inventory.ini playbook.yml
\`\`\`

## Captura de la ejecución exitosa
![Ejecución exitosa](capture.png)