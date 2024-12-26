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








## Description du problème : 

1. Le premier problème concerne le fichier de zone du soa. En effet, il contient une mauvaise adresse IP ce qui rend le serveur web injoignable.
2. Le deuxième problème est que certains dossiers et fichiers sont manquants ce qui empêche le lancement de apache.
3. 
4. 

## Proposition de solution : 

1. Il faut modifier le fichier de zone et changer le 7 en 4 qui correspond à l'adresse du serveur web.

![Capture d'écran 2024-12-26 190354](https://github.com/user-attachments/assets/3a452a2f-7f69-4d3d-a994-e0c09fb8f824)

Je vérifie si tout est ok.

![image](https://github.com/user-attachments/assets/4c32afe9-4cde-4c4b-9d08-8dfb6aa46270)

J'effectue également un dig pour voir si maintenant il affiche bien la bonne adresse.

![image](https://github.com/user-attachments/assets/1353ed08-c567-4ac3-8ec9-df1eb3bb7e18)

2. Il faut créer les différents dossiers et fichiers avec les commandes données au cours

![image](https://github.com/user-attachments/assets/7b0587f0-c8f6-497b-943a-c561f5df1d93)

3. 
4. 










