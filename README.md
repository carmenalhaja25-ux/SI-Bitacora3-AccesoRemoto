# SI-Bitacora3-AccesoRemoto
Primero, he modificado el archivo docker-compose.yml y lo he guardado en una carpeta llamada SI_Bitacora4_CarmenAlhajaGarcia.
1. He abierto una terminal en esa carpeta y he escrito el comando docker-compose up -d.
<img width="957" height="713" alt="Captura de pantalla 2026-05-08 093615" src="https://github.com/user-attachments/assets/4465c4d6-df5b-443b-b7b8-06ee93604a16" />

2. Luego, he verificado que lab_ssh_servidor y lab_rdp_servidor con el comando docker ps, y efectivamente, estaban corriendo.
<img width="1631" height="130" alt="Captura de pantalla 2026-05-08 094628" src="https://github.com/user-attachments/assets/639d9493-8d03-4d5a-b7de-eea5cf7b5944" />

3. Paso A (Conexión Inicial): Conéctate al contenedor usando ssh alumno@localhost -p 2222. La contraseña es sistemas_informaticos. Me dice "Permission denied", lo que he hecho ha sido pulsar enter hasta que me ha dado permiso a la tercera y me ha salido el mensaje "Welcome to OpenSSH Server".
<img width="776" height="276" alt="Captura de pantalla 2026-05-08 093627" src="https://github.com/user-attachments/assets/492216da-5150-4e4b-8f3b-864ad2d2db8f" />

4. Paso B (Generación de Identidad): En tu máquina anfitriona, genera un par de llaves: ssh-keygen -t ed25519 -C "tu_correo@ejemplo.com" 
<img width="940" height="455" alt="Captura de pantalla 2026-05-08 100329" src="https://github.com/user-attachments/assets/80a6086a-daa4-45ea-b960-306fa0c55c54" />

5. Al intentar abrir mi cliente de Escritorio Remoto (MSTSC en Windows o Remmina en Linux) y apuntar a localhost:3389, me ha dado error. Así que me he ido a http://localhost:3000.
<img width="656" height="571" alt="Captura de pantalla 2026-05-08 101739" src="https://github.com/user-attachments/assets/655c86b2-88da-4d74-9505-e9b3fcf8a1b6" />

6. La pruebha de éxito sería: En el escritorio de mi navegador en http://localhost:3000 he creado un archivo de texto llamado PRUEBA_LOGRADA.txt con el mensaje HTTP/Web.
<img width="774" height="733" alt="image" src="https://github.com/user-attachments/assets/ebaa6686-14fc-474e-a0b3-a6bcc9c56228" />
