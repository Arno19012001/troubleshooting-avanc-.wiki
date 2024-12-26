## Identification du problème : 

Le directeur a l'habitude d'accéder au site web interne de l'entreprise en tapant l'URL raccourcie "http://www/" dans son navigateur. Depuis peu, cela ne fonctionne plus.

Récemment, le stagiaire a été renvoyé suite à une accumulation d'erreurs. Il semblerait qu'il soit parti fâché, en laissant quelques "surprises" dans les configurations.

Pourrez-vous faire en sorte que le directeur puisse à nouveau accéder à l'intranet selon ses habitudes?

## Collecte des symptômes : 

### L'outil ping et dig : 

J'effectue sur le directeur un ping et un dig www.woodytoys.lab.

![image](https://github.com/user-attachments/assets/32176605-b961-4f24-b44e-b91c5c4f0ee2)

![Capture d'écran 2024-12-26 184732](https://github.com/user-attachments/assets/cb555fbf-d1e1-4420-8ca8-396767e90955)


Le dig fonctionne mais il y a un problème avec le ping. On voit s'afficher Destination Host Unreachable.

#### Wireshark : 

J'effectue une capture entre le switch et le résolveur. 

![Capture d'écran 2024-12-26 184912](https://github.com/user-attachments/assets/b5e4b5e6-bfc0-4be9-a5b8-3c587ee7050b)

On peut constater que la résolution du nom de domaine se fait correctement mais que l'adresse ip donnée n'est pas la bonne. En effet, l'adresse du serveur web est 192.168.0.4 et non 192.168.0.7.

![image](https://github.com/user-attachments/assets/c0253125-4308-42b1-a783-409876a372a0)

Je vais regarder dans le fichier de zone du soa pour voir ce qui est noté.

![Capture d'écran 2024-12-26 190208](https://github.com/user-attachments/assets/4c66f812-ee9a-4f43-baca-1b2c5b6b9a1b)

On peut voir que c'est .7 qui est noté et non .4.

### apache2ctl start et logs : 

Quand j'effectue la commande pour démarrer apache, une erreur apparaît.
 
![image](https://github.com/user-attachments/assets/5febec6c-b0e7-4ef2-9846-39f7aa68315c)

Je vais donc aller voir si il y a un problème dans les logs ou si il manque des répertoires.

![image](https://github.com/user-attachments/assets/251d781d-6ddb-4f6e-878f-683d2efc6095)

![image](https://github.com/user-attachments/assets/453c8e6f-fde9-4ea5-abc3-e5833a86dfa0)

Il semble ne pas y avoir d'erreur en ce qui concerne les logs.

En regardant plus haut, je vois qu'en fait la console affiche qu'il manque plusieurs file ou directory.

![Capture d'écran 2024-12-26 191823](https://github.com/user-attachments/assets/a9bb8799-ced7-416e-b082-ba919e4a9130)

### L'outil netstat -nltpu : 

Lors du démarrage de apache j'ai pu constater que le service utilisait la loopback au lieu du réseau 192.168.0.0.

![image](https://github.com/user-attachments/assets/c3751bd1-b86b-478f-9c55-51db6a913087)

J'effectue donc un netstat pour confirmer mes soupçons.

![image](https://github.com/user-attachments/assets/6ea70e85-b7ab-4e46-9882-6094066b9119)

On voit que le service fonctionne bien sur l'adresse de loopback ce qui n'est pas bon.

Je vais jeter un oeil dans le fichier ports.conf mais également dans celui de www-woodytoys-lab.conf.

![image](https://github.com/user-attachments/assets/99b1c92e-968c-4d04-8e3a-a24a0e69f259)

![image](https://github.com/user-attachments/assets/3943aa15-7934-43bb-a105-729a263f897f)

On voit que dans les 2 fichiers la loopback est utilisée ce qui n'est pas correct !

### L'outil links : 

Je fais un links http://www.woodytoys.lab.

![image](https://github.com/user-attachments/assets/e7d8879c-65c1-4a9a-a062-1954b31516bc)

Tout se passe correctement la page s'affiche bien. Cependant ce n'est pas le cas avec la commande raccourcie : ```links http://www```. J'ai donc lancé une capture wireshark entre le directeur et le switch.

![Capture d'écran 2024-12-26 200733](https://github.com/user-attachments/assets/6f248f15-6b5a-44a3-aae6-79571b808bc9)

#### Wireshark : 

![Capture d'écran 2024-12-26 200811](https://github.com/user-attachments/assets/2bec8d31-8b24-40fd-874b-e0d8f797c137)

On peut constater qu'il y a un Servor failure. En effet, le client envoie comme requête ```www.woodytoys.tab``` au lieu de ```www.woodytoys.lab```.

Le client directeur utilise surement un fichier resolv.conf qui utilise le nom de domaine woodytoys.tab au lieu du nom woodytoys.lab.

![image](https://github.com/user-attachments/assets/76f04fcb-56d7-46d0-8947-e6e292b23ad6)

En allant dans le fichier on voit que c'est bien ça.


## Description du problème : 

1. Le premier problème concerne le fichier de zone du soa. En effet, il contient une mauvaise adresse IP ce qui rend le serveur web injoignable.

2. Le deuxième problème est que certains dossiers et fichiers sont manquants ce qui empêche le lancement de apache.

3. Le service fonctionne sur l'adresse de loopback alors qu'il devrait fonctionner sur celle du réseau 192.168.0.0.

4. Le poste directeur a un fichier qui a été modifié /etc/resolv.conf. On a l'adresse qui n'est plus woodytoys.lab mais woodytoys.tab ce nous empêche d'accéder à la page web avec la commande ```links http://www```

## Proposition de solution : 

1. Il faut modifier le fichier de zone et changer le 7 en 4 qui correspond à l'adresse du serveur web.

![Capture d'écran 2024-12-26 190354](https://github.com/user-attachments/assets/3a452a2f-7f69-4d3d-a994-e0c09fb8f824)

Je vérifie si tout est ok.

![image](https://github.com/user-attachments/assets/4c32afe9-4cde-4c4b-9d08-8dfb6aa46270)

J'effectue également un dig pour voir si maintenant il affiche bien la bonne adresse.

![image](https://github.com/user-attachments/assets/1353ed08-c567-4ac3-8ec9-df1eb3bb7e18)

2. Il faut créer les différents dossiers et fichiers avec les commandes données au cours.

![image](https://github.com/user-attachments/assets/7b0587f0-c8f6-497b-943a-c561f5df1d93)

3. Il faut modifier le fichier ports.conf et www-woodytoys-lab.conf. Dans le fichier ports.conf il faut juste enlever la loopback et la remplacer par une *. Il faut également le faire pour les fichiers des VirtualHost.

On fait ensuite un netstat pour vérifier que les changements fonctionnent correctement.

![image](https://github.com/user-attachments/assets/2021e5fc-8b3d-4595-ad37-07c1007c97a4)

On voit que tout est ok maintenant.

4. Il faut modifier le fichier ```resolv.conf``` et remplacer tab par lab.

Une fois cela fait on peut réessayer le links raccourci.

![image](https://github.com/user-attachments/assets/9b72a779-9db5-4d20-ace8-6bb1a59f1389)

![image](https://github.com/user-attachments/assets/cd1f807f-c067-4f31-ab5b-865fb75832e7)

Le problème est donc résolu on peut à nouveau accéder au site web interne via le raccourci http://www .










