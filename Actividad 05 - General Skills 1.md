- **Lets Warm Up**
-If I told you a word started with 0x70 in hexadecimal, what would it start with in ASCII?
Conversión: Hexadecimal = 70  
Valor Decimal = 7x16¹ + 0x16⁰ = 112  
Valor ASCII = 112 -> ==p==

- **2Warm** 
-Can you convert the number 42 (base 10) to binary (base 2)?
42 \ 2 = 21 con residuo de 0. 
21 \ 2 = 10 con residuo de 1.
10 \ 2 = 5 con residuo de 0.    
5 \ 2 = 2 con residuo de 1.
2 \ 2 = 1 con residuo de 0.
1 \ 2 = 0 con residuo de 1.
==101010==

- **Warmed Up**  
-What is 0x3D (base 16) in decimal (base 10)?
3 x 16^1 = 3 x 16 = 48
13 x 16^0 = 13 x 1 = 13
48 + 13 = ==61==

- **Bases**
-What does this bDNhcm5fdGgzX3IwcDM1 mean? I think it has something to do with bases.
bDNh | 27, 3, 13, 33   | 011011 000011 001101 100001 | 108, 51, 97   | l3a
cm5f   | 28, 38, 57, 63 | 011100 100110 111001 111111 | 114, 110, 95 | rn_
dGgz  | 29, 6, 33, 51   | 011101 000110 100001 110011 | 116, 104, 51 | th3
X3Iw   | 23, 63, 8, 48   | 010111 111111 001000 110000 | 95, 114, 48   | r0
cDM1 | 28, 15, 12, 53 | 011100 001111 001100 110101 | 112, 51, 53   | p35

- **First Grep**
-Can you find the flag in the file? This would be really tedious to look through manually, something tells me there is a better way.The flag is in this file.
Abrir en WSL
grep picoCTF file
==picoCTF{grep_is_good_to_find_things_e3C4b360}==

- **Obedient Cat**
-This file has a flag in plain sight (aka "in-the-clear").
Abrir en WSL
cat flag
==picoCTF{s4n1ty_v3r1f13d_9b8fa0bc}==

- **what's a net cat?**
-Using netcat (nc) is going to be pretty important. Can you connect to fickle-tempest.picoctf.net at port 53440 to get the flag?
Abrir en WSL
nc fickle-tempest.picoctf.net 53440
==picoCTF{nEtCat_Mast3ry_5BBB6400}==

- **plumbing**
-Sometimes you need to handle process data outside of a file. Can you find a way to keep the output from this program and search for the flag?Connect to fickle-tempest.picoctf.net 57448.
Abrir en WSL
nc fickle-tempest.picoctf.net 57448 | grep picoCTF
==picoCTF{digital_plumb3r_1eBfC512}==

- **Glitch Cat**
-Our flag printing service has started glitching!  $ nc saturn.picoctf.net 57422
Abrir en WSL
nc saturn.picoctf.net 57422
python3 -c "print('picoCTF{gl17ch_m3_n07_' + chr(0x+ chr(0x63) + chr(0x34) + chr(0x32) + chr(0x61) + chr(0x34) + chr(0x35) + chr(0x64) + '}')"
==picoCTF{gl17ch_m3_n07_9c42a45d}==

- Nice netcat...
-There is a nice program that you can talk to by using this command in a shell:$ nc wily-courier.picoctf.net 62019, but it doesn't speak English...
Abrir en WSL
nc wily-courier.picoctf.net 62019
nc wily-courier.picoctf.net 62019 | tr -d '\n'
Traducir 112 105 99 111 67 84 70 123 103 48 48 100 95 107 49 116 116 121 33 95 110 49 99 51 95 107 49 116 116 121 33 95 101 57 99 56 53 125 10 a ASCII
==picoCTF{g00d_k1tty!_n1c3_k1tty!_e9c85}==