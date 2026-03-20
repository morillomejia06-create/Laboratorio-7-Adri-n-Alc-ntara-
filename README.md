====================================
PRACTICA 1: NFS (Servidor y Cliente)
====================================
# SERVIDOR
sudo apt update
sudo apt install nfs-kernel-server -y
sudo mkdir /OS3
cd /OS3
sudo touch Adrian{1..100}.txt
sudo chmod -R 777 /OS3
sudo chown -R nobody:nogroup /OS3
sudo nano /etc/exports
# agregar:
/OS3 *(rw,sync,no_subtree_check)
sudo exportfs -a
sudo systemctl restart nfs-kernel-server

# CLIENTE
sudo apt update
sudo apt install nfs-common -y
sudo mkdir /mnt/OS3
sudo mount IP_SERVIDOR:/OS3 /mnt/OS3
ls /mnt/OS3

# MONTAJE AUTOMATICO
sudo nano /etc/fstab
# agregar:
IP_SERVIDOR:/OS3 /mnt/OS3 nfs defaults 0 0

--------------------------------------------------
=============================
PRACTICA 2: SAMBA FILE SERVER
=============================

# SERVIDOR
sudo apt update
sudo apt install samba -y
sudo systemctl enable smbd
sudo systemctl start smbd

sudo mkdir /samba/OS3
cd /samba/OS3
sudo touch adrian{1..100}.txt

# Permisos
sudo chmod -R 777 /samba/OS3

# Archivo de configuracion samba
sudo nano /etc/samba/smb.conf

# Reiniciar servicio
sudo systemctl restart smbd

# CREAR USUARIO
sudo adduser usuario
sudo smbpasswd -a usuario

--------------------------------------------------
=============================
PRACTICA 3: SAMBA AD (DOMINIO)
==============================

# LIMPIAR
sudo systemctl stop smbd nmbd winbind samba-ad-dc
sudo mv /etc/samba/smb.conf /etc/samba/smb.conf.bak
sudo rm -rf /var/lib/samba/*

# CREAR DOMINIO
sudo samba-tool domain provision --use-rfc2307 --interactive

# INICIAR SERVICIO
sudo systemctl start samba-ad-dc
sudo systemctl enable samba-ad-dc

# VERIFICAR
sudo systemctl status samba-ad-dc

# CREAR USUARIO
sudo samba-tool user add lanegracubana

--------------------------------------------------

# WINDOWS (CMD ADMIN)

# VERIFICAR
ping SO3.INET
nslookup SO3.INET

# UNIR AL DOMINIO
sysdm.cpl

# LOGIN
SO3\lanegracubana
