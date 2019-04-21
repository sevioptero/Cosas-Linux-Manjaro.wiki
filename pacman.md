[[_TOC_]]


# Instalar paquetes
## Instala un paquete
```bash
sudo pacman -S “paquete”
```
## Sincroniza repositorios e instala el paquete
```bash
sudo pacman -Sy “paquete”
```
# Actualizar paquetes
## Sincroniza repositorios
```bash
sudo pacman -Sy
```
## Fuerza la sincronización de repositorios incluso para paquetes que parecen actualizados
```bash
sudo pacman -Syy
```
## Sincroniza repositorios y actualiza paquetes
```bash
sudo pacman -Syu
```
## Fuerza sincronización y actualiza paquetes
```bash
sudo pacman -Syyu
```
## Fuerza sincronización y actualiza paquetes, con downgrade
Además de lo anterior, si en los repositorios la versión de algún paquete es inferior a la instalada hace el downgrade.
```bash
sudo pacman -Syyuu
```
## Actualiza paquetes sin sincronizar repositorios
```bash
sudo pacman -Su   
```

# Buscar paquetes
## Busca un paquete
```bash
pacman -Ss “paquete”
```
## Muestra información detallada de un paquete
```bash
pacman -Si “paquete” 
```
## Lista los paquetes que pertenecen a un grupo
```bash
pacman -Sg “grupo”   
```
## Busca un paquete ya instalado
```bash
pacman -Qs “paquete” 
```
## Muestra información detallada de un paquete ya instalado
```bash
pacman -Qi “paquete” 
```
## Muestra paquetes huérfanos
```bash
pacman -Qdt          
```

# Eliminar paquetes
## Borra paquete sin sus dependencias
```bash
sudo pacman -R “paquete”  
```
## Borra paquete y sus dependencias no utilizadas
```bash
sudo pacman -Rs “paquete” 
```
## Consultar los paquetes huérfanos
Listar los paquetes que no dependen de ninguna aplicación. 
```bash
sudo pacman -Qdt
```
## Eliminar los paquetes huérfanos
En caso de que haya paquetes huérfanos se eliminan así:
```bash
sudo pacman -Rns $(pacman -Qdtq)
```

# Manejo de la caché de paquetes
## Borrar las versiones anteriores de la carpeta de caché
```bash
sudo pacman -Sc
```
## Borrar completamente la carpeta de caché
```bash
sudo pacman -Scc
```

# Notas sobre pacman
* [Manjaro wiki - Pacman Tips](https://wiki.manjaro.org/index.php?title=Pacman_Tips)
* [pacman/Tips and tricks (Español)](https://wiki.archlinux.org/index.php/Pacman/Tips_and_tricks_(Español))

# Actualizar la lista de mirrors de los repositorios de Manjaro
```bash
sudo pacman-mirrors --fasttrack
```
# Recursos
* [Manjaro Wiki - Use pacman-mirrors to Set the Fastest Download Server](https://wiki.manjaro.org/index.php?title=Use_pacman-mirrors_to_Set_the_Fastest_Download_Server)
* [Mantenimiento y optimización de Manjaro, los comandos](http://felinfo.blogspot.com/2014/06/mantenimiento-y-optimizacion-de-manjaro.html)
