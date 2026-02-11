- **Based**
-To get truly 1337, you must understand different data encodings, such as hexadecimal or binary. Can you get the flag from this program to prove you are on the way to becoming 1337?
Additional details will be available after launching your challenge instance.
Convertir 01110000 01100101 01100001 01110010 A palabra
Pear
Convertir o164 o141 o142 o154 o145 a palabra
Table
Convertir 636f6e7461696e6572 a palabra
Container
Recibir la bandera ==picoCTF{learning_about_converting_values_DF19A0E8}==

- **strings it**
-Can you find the flag in file without running it?
Copiar el Link del archivo
https://challenge-files.picoctf.net/c_fickle_tempest/53c039e64942b1c4334781c4987ba7e2ba54f0b2bf39f52c65f3a65dfcbf4194/strings
Con wget y la URL descargamos el archivo
Con file strings vemos que tipo de archivo es
Con cat strings vemos que hay dentro del archivo
Con strings strings podemos extraer las cadenas de texto
Con strings y grep junto a la palabra pico como referente para obtener la bandera
==picoCTF{5tRIng5_1T_A1b9ECAa}==

- **Wave a flag**
-Can you invoke help flags for a tool or binary? This program has extraordinarily helpful information...warm
Con WSL usamos file warm y vemos que tipo de archivo es
Al ser ejecutable usamos ./warm
Nos dira: Hello user! Pass me a -h to learn what I can do!
Usamos ./warm -h
Tenemos la bandera ==picoCTF{b1scu1ts_4nd_gr4vy_6635aa47}==

- **Static ain't always noise**
-Can you look at the data in this binary? The bash script might help. static, ltdis.sh
En WSL vemo que tipo de archivos son con File
Los Ejecutamos a ambos con ./
./static nos da Oh hai! Wait what? A flag? Yes, it's around here somewhere!
./ltdis.sh no nos da nada por si solo
./ltdis.sh static usamos static como argumento y nos genera un archivo static.ltdis.strings
Lo ejecutamos con cat static.ltdis.strings.txt | grep pico y tenemos la bandera
==picoCTF{d15a5m_t34s3r_20335e41}==

- **useless**
-There's an interesting script in the user's home directoryThe work computer is running SSH. We've been given a script which performs some basic calculations, explore the script and find a flag.
Hostname: saturn.picoctf.net
Port:     63119
Username: picoplayer
Password: password
Con la información que tenemos nos podemos conectar a ese directorio usando
ssh picoplayer@saturn.picoctf.net -p 6311
Luego de preguntarnos si queremos acceder y usar el password que tambien nos dieron entraremos
Con ls podemos ver los archivos y veremos uno llamado useless
Lo exploramos con el comando cat
Al final nos dice que debemos leer el manual, osea usar el comando man
Al final de este podemos ver la bandera 
==picoCTF{us3l3ss_ch4ll3ng3_3xpl0it3d_8504}==

- **Tab, Tab, Attack**
-Using tabcomplete in the Terminal will add years to your life, esp. when dealing with long rambling directory structures and filenames. Addadshashanammu.zip
Extraemos el zip con unzip
Vamos a abrir cada carpeta hasta el final con cd
Addadshashanammu/Almurbalarammi/Ashalmimilkala/Assurnabitashpi/Maelkashishi/Onnissiralis/Ularradallaku
vemos 2 archivos con el mismo nombre y veremos que tipo de archivo es con file
Al ser uno ejecutable simplemente escribimos ./fang-of-haynekhtnamet
y recibimos la bandera ==picoCTF{l3v3l_up!_t4k3_4_r35t!_fc588427}==

- **Magikarp Ground Mission**
-Do you know how to move between directories and read files in the shell? Start the container, ssh to it, and then ls once connected to begin.Login via ssh as ctf-player with the password, 8c606eb1 on the host wily-courier.picoctf.net and port 53587.
Con los datos que nos proporcionaron debemos iniciar sesión con ssh ctf-player@wily-courier.picoctf.net -p 53587 y ingresar con el password también proporcionado.
Al usar ls vemos que tenemos 2 archivos .txt por lo que simplemente podemos usar cat en ambos
con cat 1of3.flag.txt obtenemos
picoCTF{xxsh_
con cat instructions-to-2of3.txt
nos da una pista para continuar, en este caso seria Next, go to the root of all things, more succinctly `/` con lo que usaremos cd / y en la nueva ruta usaremos ls para ver los nuevos archivos que igualmente los que nos sirven son .txt y volveremos a usar cat
Con cat 2of3.flag.txt obtenemos
0ut_0f_//4t3r_
con cat instructions-to-3of3.txt nos da Lastly, ctf-player, go home... more succinctly `~`, por lo que usaremos cd ~ y comprobamos que archivos tenemos con ls y ahora es solo un archivo txt
Con cat 3of3.flag.txt obtenemos
0b24fc4f}
Por lo que solo nos queda unir las piezas para obtener la bandera
==picoCTF{xxsh_0ut_0f_//4t3r_0b24fc4f}==

- **repetitions**
-Can you make sense of this file? Download the file here.
Con el archivo descargado vemos que tipo de archivo es con file enc_flag
Nos dice que es ASCII por lo que podemos verlo con cat enc_flag
Muestra un gran texto el cual podemos decodificar con base 64 --decode aunque tendremos que hacerlo varias veces para obtener la bandera
cat enc_flag | base64 --decode | base64 --decode | base64 --decode | base64 --decode | base64 --decode | base64 --decode
==picoCTF{base64_n3st3d_dic0d!n8_d0wnl04d3d_de523f49}==

- **Big zip**
-Unzip this archive and find the flag. Download zip file
Extraemos el archivo descargado con unzip
Entramos a la carpeta con cd y dentro podemos buscar la bandera usando simplemente 
grep -r "pico"
Con esto obtenemos information on the record will last a billion years. Genes and brains and books encode ==picoCTF{gr3p_15_m4g1c_ef8790dc}==

- **First Find**
-Unzip this archive and find the file named 'uber-secret.txt' Download zip file
Podemos usar unzip en el archivo o simplemente usar Strings en el para ver el contenido de este y sus carpetas
Podemos hacer 2 cosas usar simplemente un grep o un cat en la ruta mas grande (En este caso terminaria en un .txt llamado uber-secret), si queremos la bandera lo mas rápido vamos al grep y recibimos
==picoCTF{f1nd_15_f457_ab443fd1}==