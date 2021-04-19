 **Bitácora-SistemasOperativos** 
***

![Imagen1](https://www.hostgator.mx/blog/wp-content/uploads/2019/08/comandos-basicos-linux-primeros-pasos-blog-hostgator.png)

* **ls**: Lista contenido del directorio (ls -l/ usr / bin).
* **sudo**: Permite realizar tareas que requieren permisos de administrador.(sudo apt install).
* **clear**: Borrar pantalla ( cls).
* **pwd**: Muestra la ruta del directorio actual.
* **cd o chdir**: Cambia de directorio (cat dict1 o cat dict).
* **touch**: Permite crear un archivo nuevo (touch archivo.txt).
* **vi [fich]**: Edita el archivo (vi.profile).
* **cat**: Concatena y muestra archivos (cat archivo.txt /etc /passwd).
* **uname**: Imprimirá información detallada sobre tu sistema(uname -a).
* **top**: Mostrara una lista de los procesos en ejecución y consumo del CPU.
* **ps [axiu]**: Muestra información sobre procesos que se estan ejecutando (ps -aux).
* **kill**: Matar un proceso(kill -9 2940 /kill 1234).
* **find**: Encuentra archivos (find .-name ".abc").
* **locate**: Localizar un archivo (locate -i notas).
* **cp archivo1 archivo2**: Copia archivo1 como archivo2 manteniendo el original.
* **cp archivo /directorio**: Copia archivo en directorio manteniendo el nombre.
* **rm archivo**:Borra archivo.
* **rm -rf directorio**:Borra el directorio y lo que tenga sin confirmacion.
* **pwd**:Visualiza el directorio actual de trabajo.
* **passwd**:Cambia contraseña de usuario.
* **mkdir directorio**:Crea un nuevo directorio.
* **chown**:Da permisos de acceso ej www-data:www-data.
* **chmod**:Da permisos de lectura y escritura a los archivos y carpetas.
* **nano archivo**:Permite editar el contenido del archivo.
* **df -h**:Muestra las unidades de almacenamiento.
* **fdisk -l**:Muestra información de disco.
* **cat archivo**:Despliega la información que contiene un archivo.
* **sudo ufw allow 22**: Habilita el puerto 22
* **sudo ufw enable**: habilita el firewall
* **sudo apt install wget apt-transport-https software-properties-common**: Pra instalar webmin
* **wget -q http://www.webmin.com/jcameron-key.asc -O- | sudo apt-key add -**:Adjunta el webmin GPG key
* **sudo add-apt-repository "deb [arch=amd64] http://download.webmin.com/download/repositorysarge contrib**:Añadimos el webiman repositorio a la lista de recursos
* **sudo systemctl status webmin**: Estado del webmin.
* **sudo ufw allow 10000/tcp**: Habilitar puerto y protocolo.
* **sudo apt install -y vsftpd**:Instalar servidor ftp.
* **systemctl status vsftpd**: Verificar que este corriendo el servicio vsftpd.
* **ENTORNO GRAFICO**
* **sudo apt install xfce4**: nos permite instalar cfce4
* **sudo apt install x11vnc**: nos permite acceder de manera remota con interface grafica.
* **FIREWALL**
* **sudo ufw default deny incoming y sudo ufw default allow outgoing**: Ajustes predeterminados de los puertos.
* **sudo apt-get install apache2**: nos permite instalar el servidor web apache.
** **sudo apt-get install mysql-server**: nos permite instalar MySQL
* **sudo service mysql start**: Inicia el servicio MySQL.







