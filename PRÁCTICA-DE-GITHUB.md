## REPORTE: PRÁCTICA DE GITHUB

*Se trabajó en la línea de comandos de Windows*
1. Se creó un repositorio para la práctica en modo público y añadiéndole un archivo README.md.
> ![Así se ve nuestro repositorio en la página de GitHub](https://github.com/arianaishmo/practica_git/blob/main/assets/creacion.PNG?raw=true)

2. Posteriormente se copió el link del repositorio para clonarlo en nuestra máquina, ubicamos dónde queremos que esté almacenado con _cd_, de modo que tengamos el repositorio localmente.

> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/git_clone.PNG?raw=true)

3. Revisamos con _dir_ (este comando se usa en cmd de Windows como ls), y observamos que ya está nuestro repositorio localmente.
> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/dir.PNG?raw=true)

4. Nos posicionamos en el repositorio con _cd_ y revisamos con _git status_, observamos que nuestro árbol está limpio, estamos en el main branch y que no hay nada que actualizar por el momento.
> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/gin_status1.PNG?raw=true)

5. Agregamos un documento _hello-world.txt_ al repositorio y revisamos con _git status_. Podemos observar que GitHub mismo nos dice que tenemos un archivo que aún no tiene _commit_ y que tenemos que hacer un _add_ antes.
> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/hello_world_gitstatus.PNG?raw=true)

6. Hacemos pues lo que nos sugiere y revisamos con _git status_.
> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/git_add_hw.PNG?raw=true)

7. Hacemos _commit_ agregando un comentario. Agregar un comentario es importante, ya que sin este GitHub no nos permite hacer _commit_, además de que nos ayuda a saber qué estamos agregando y mantener al equipo al tanto.
> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/git_commit_hw.PNG?raw=true)

8. Hacemos un _push_ para agregar al repositorio en línea, ya que por el momento todos los cambios se encuentran localmente.
> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/git_push_hw.PNG?raw=true)

9. Suponiendo que alguien más agregó un archivo al repositorio en línea, agregamos un archivo desde la página de GitHub.
> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/sim_colega.PNG?raw=true)

y hacemos un _git pull_ para halar los archivos agregados en línea por otra persona (como sucede normalmente en un repositorio de un proyecto) y poder comenzar a trabajar con la última versión:
> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/git_pull_col.PNG?raw=true)

# Creación y manejo de ramas
1. Vemos las ramas creadas al momento con _git branch_, por ahora sólo tenemos la principal, _main_:
> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/gitbranch1.PNG?raw=true)

creamos una nueva rama con el comando _git checkout -b features_ y revisamos que se haya creado con _git branch_ y observamos que estamos posicionados en 
la rama que acabamos de crear:
> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/branch_fea.PNG?raw=true)

nos podemos regresar a la rama main con _git checkout main_ y posicionarnos de nuevo en la rama main.

2. Editamos el archivo README.txt y revisamos con un _git status_, para esto estamos posicionados en la rama de features. Observamos que nuestro archivo ha sido modificado:
> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/modiREADMW.PNG?raw=true)

Realizamos un _git add_ y _git commit -m “archivo README.md actualizado” _, todos estos cambios sólo se hacen dentro de la rama de features, que es en la que estamos posicionados, por lo que lo que se modifique en esta rama no afectará a la principal hasta que hagamos _git push –set-upstream origin feature_ sincronizando con el repositorio remoto:
> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/git_main_fea.PNG?raw=true)

3. GitHub nos permite ver los archivos modificados y además ver en dónde se modificaron dentro del archivo con _git diff feature_:
> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/diff_READ.PNG?raw=true)
Se puede ver que agregamos la frase *README modificado*

4. Nos vamos a la página de GitHub y damos a _Compare&Pull request_ y agregamos un comentario sobre la modificación del README:
> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/pullrequest.PNG?raw=true) 
Y realizamos un _merge_ desde aquí, podemos observar cómo los íconos cambian y nos muestran que nuestra _branch_ está ya reencontrada con la principal:
> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/merge.PNG?raw=true)

5. Sincronizamos nuestro repositorio local con el remoto con un _git pull_:
> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/gitpull_2.PNG?raw=true)

6. Eliminamos la rama que terminamos de usar, primero localmente con _git branch -d features_ y luego la eliminamos del repositorio remoto con _git push origin --delete features_:
> ![](https://github.com/arianaishmo/practica_git/blob/main/assets/dbranch.PNG?raw=true)


