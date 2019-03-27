Pour utiliser Archetype, il faut installer trois logiciels : Docker,
Kitematic (facultatif mais recommandé) et Archetype. Les logiciels
comprennent plus de 1Go de données ensemble : donc il faut avoir assez
d’espace de stockage et un bon réseau pour les télécharger.
L’installation prends un peu de temps mais il ne faut le faire qu’une
fois.

Pour les utilisateurs de Windows: veuillez noter que la virtualisation
doit être activée pour utiliser Docker. Les instructions pour vérifier
si votre ordinateur en est équipé, et comment le réparer si ce n'est pas
le cas, sont disponibles à l'adresse suivante:
[https://www.trishtech.com/2017/08/check-if-virtualization-is-enabled-in-windows-10/](https://www.trishtech.com/2017/08/check-if-virtualization-is-enabled-in-windows-10/)

Les instructions en anglais sont à
l'adresse [https://hub.docker.com/r/kingsdigitallab/archetype/](https://emea01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fhub.docker.com%2Fr%2Fkingsdigitallab%2Farchetype%2F&data=01%7C01%7Cpeter.stokes%40kcl.ac.uk%7Cc8b9359b386847117f5108d530e17048%7C8370cf1416f34c16b83c724071654356%7C0&sdata=ob9MtE0yggvlCzyfRdsEVYNhtMbBcTJOCwNojifzqNs%3D&reserved=0) &gt;
‘How to install Docker and Kitematic’ et ‘How do I install Archetype for
Docker?’. Voici les instructions en français, et aussi des captures
d’écran en piece jointe :

1. Téléchargez et installez ‘Docker Community Edition (Stable)’ (Docker
CE Stable): 
  * Mac: [https://store.docker.com/editions/community/docker-ce-desktop-mac](https://emea01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fstore.docker.com%2Feditions%2Fcommunity%2Fdocker-ce-desktop-mac&data=01%7C01%7Cpeter.stokes%40kcl.ac.uk%7Cc8b9359b386847117f5108d530e17048%7C8370cf1416f34c16b83c724071654356%7C0&sdata=Siggz9KacU%2FIEMDGUOIlMM5HlJUb0ESKPRLyTgPFTp4%3D&reserved=0)
  * Windows: [https://store.docker.com/editions/community/docker-ce-desktop-windows](https://emea01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fstore.docker.com%2Feditions%2Fcommunity%2Fdocker-ce-desktop-windows&data=01%7C01%7Cpeter.stokes%40kcl.ac.uk%7Cc8b9359b386847117f5108d530e17048%7C8370cf1416f34c16b83c724071654356%7C0&sdata=3fO3cCPy1saCTJlXwZpWhcPyKp84%2FQdOP%2BQLGWfIAy0%3D&reserved=0)
  * Linux Ubuntu: [https://store.docker.com/editions/community/docker-ce-server-ubuntu](https://emea01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fstore.docker.com%2Feditions%2Fcommunity%2Fdocker-ce-server-ubuntu&data=01%7C01%7Cpeter.stokes%40kcl.ac.uk%7Cc8b9359b386847117f5108d530e17048%7C8370cf1416f34c16b83c724071654356%7C0&sdata=LJVk17YIkGx2ilkOQ7g%2Bhrr6MiygXlmd55fR%2FelWeo4%3D&reserved=0)
  * Autres systèmes: [https://store.docker.com/search?offering=community&type=edition](https://emea01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fstore.docker.com%2Fsearch%3Foffering%3Dcommunity%26type%3Dedition&data=01%7C01%7Cpeter.stokes%40kcl.ac.uk%7Cc8b9359b386847117f5108d530e17048%7C8370cf1416f34c16b83c724071654356%7C0&sdata=r%2FkTBk2ylAhFODA%2BKw%2ByJXsQd6Z1Md4FoWVdDfvECds%3D&reserved=0) 

2. Téléchargez et installez ‘Kitematic’: [https://github.com/docker/kitematic/releases](https://emea01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fdocker%2Fkitematic%2Freleases&data=01%7C01%7Cpeter.stokes%40kcl.ac.uk%7Cc8b9359b386847117f5108d530e17048%7C8370cf1416f34c16b83c724071654356%7C0&sdata=7VGabweGVN1ihGzk48a0jyS4z9ILX3jRsAhL5aJxMfA%3D&reserved=0)

   Nous utilisons Kitematic pour télécharger, installer, contrôler Archetype lui-même:

3. Lancez Kitematic. Il vous demande de créer un compte mais c’est
facultatif : vous pouvez le sauter. NB Pour Linux, il faut lancer
Kitematic en mode ‘superuser’ (avec sudo).

4. Dans Kitematic, cliquer sur ‘Docker CLI’ (en bas à gauche)

5. Vous devriez voir une fenêtre de terminal où vous pouvez taper
dedans. Copier et coller le suivant, selon votre système :

   Windows :

   `docker pull kingsdigitallab/archetype:latest; docker run -d --name archetype -p 9080:80 kingsdigitallab/archetype:latest; echo ”INSTALLED”;`

   Mac/Linux :

   `docker pull kingsdigitallab/archetype:latest; docker run -d --name archetype -v \~/Documents/Kitematic/archetype/home/digipal/digipal\_project:/home/digipal/digipal\_project:cached -p 9080:80 kingsdigitallab/archetype:latest; echo "INSTALLED”;`

   Archetype sera téléchargé, installé et lancé tout seul. Attendez de voir le mot ‘INSTALLED’ dans le terminal. Il prend assez de temps : soyez patient !

6. Vous pourriez fermer le terminal (tapez CTRL-D ou ‘exit’).

7. Dans Kitematic, vous devriez voir ‘Archetype (archetype:latest)’ à
gauche au-dessous de ‘Containers’. Cliquez-le. Dans la boite noire
‘Container logs’ en Archetype vous devriez voir ‘WEBSITE IS RUNNING’.
Sinon attendez encore.

   **Si vous utilisez Windows et vous recevez un message d'erreur concernant Hyper V, VT-x, AMD-V ou similaire**, vous n'avez probablement pas activé la virtualisation sur votre ordinateur. Les instructions pour vérifier si votre machine en est équipée, et comment la réparer si ce n'est pas le cas, sont disponibles sur <https://www.trishtech.com/2017/08/check-if-virtualization-is-enabled-in-windows-10/>

8. Ouvrir l’URL [http://localhost:9080](http://localhost:9080/) dans
votre navigateur. Vous devriez voir le site Archetype. Sinon, vous
pourriez cliquer sur l’icône en Kitematic avec la forme d'un carré avec
une flèche a droit de ‘Web Preview’. 

La prochaine fois que vous voudriez utiliser Archetype, il ne faudra que
lancer Kitematic, cliquer sur l’icône ‘Start’, et attendez le message
‘WEBSITE IS RUNNING’.
