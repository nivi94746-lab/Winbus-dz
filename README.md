
le code est programe avec Julia done des solution program linear 

EXAMPLE 1
max z = x1 + 3x2 + 5x3 + 2x4

s.c 
x1 2x2 3x3 1x4 <= 3
2x1 x2 x3 2x4 <=4


input : 

4 			// pour le nombre de la variable
2			// pour le nombre de la contraint

1 3 5 2			// coefficient de la function objectif
max

1 2 3 1			// coefficient de la contraint 1
2 1 1 2			// coefficient de la contraint 2

3 4			// Valeur c1, c2 resp
<=			// type c1
<=			// // type c1

###########################################################################
EXAMPLE 2
min z = 6x1 3x2

sc 
x1 +x2 >= 1
2x1 - x2 >=1
3x2 <=2


input: 
2
3

6 3
min

1 1
2 -1
0 3

1 1 2
>=
>=
<=
############################################################################

EXAMPLE 3
max z = 0.75x1 1.6x2 2.4x3 1.5x4

x1 2x2 3x3 x4 <= 320
3x3 -x4 <= 0
x1 -2x2 >= 20

input: 
4
3

0.75 1.6 2.4 1.5
max

1 2 3 1
0 0 3 -1
1 -2 0 0

320 0 20
<=
=
>=


