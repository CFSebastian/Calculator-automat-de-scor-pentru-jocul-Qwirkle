# Proiect Vedere Artificiala 1 - Calculator automat de scor pentru jocul Qwirkle

Versiune de Python folosita: 3.12.10

## 1. Librarii

numpy==2.1.2
opencv-python==4.12.0.88


## 2. Cum sa rulezi

### Qwirkle Connect

Codul se afla in fisierul: "Tema1-f.ipynb"

O alta resursa necesara este folderul "templatesForme", care contine 6 imagini JPG numerotate de la 1 la 6.

Inputul este luat din folderul indicat prin path-ul din variabila "pozePath", aflata in ultima celula cu cod a documentului. Tot acolo se afla si variabila ce contine tipul de fisier ce va fi procesat, de exemplu "jpg".

Programul ruleaza in mod implicit pentru 5 jocuri a cate 20 de mutari. Pentru a rula un numar diferit de jocuri sau mutari, trebuie modificate valorile superioare din "range" pentru variabilele "game" si "move" din for-urile din ultima celula. De asemenea, path-ul catre template-urile folosite este retinut in functia "clasifica_cifra(patch)", la linia unde se incarca imaginea template.

Output-ul se gaseste in folderul "463_Colt_Sebastian", creat in acelasi director cu codul sursa. Rezultatele sunt salvate sub forma de fisiere TXT. Pentru a schimba locatia in care sunt scrise rezultatele, se poate modifica variabila "folder" din functia "scrie_fisier(X, NN, pozitii, culori, forme, scor)", aflata in penultima celula cu cod din fisierul "Tema1-f.ipynb".

Mentiune: Celulele cu tot codul comentat au fost folosite pentru testare, iar path-urile respective sunt cele specifice mediului personal de lucru.

### Qwirkle Clasic

Nu am realizat nimic pentru bonus.
