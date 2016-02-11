#Initialisation

Tout d'abord on clone le dépôt:
``` git clone ```
Tu ajoutes tes fichiers dans le dossier.
Tu les ajoutes à git:
``` git add {tes fichiers} ```
Tu valides les modications:
``` git commit {la liste de tes modifs} -m {ton message} ```
Tu les envois sur le serveur:
``` git push ```

#Programmation

Le cycle à suivre est le suivant.
Tu récupères les modification sur le serveur:
``` git pull ```
Si tu à ajouté de nouveau fichier tu les ajoutes à git:
``` git add {tes fichiers} ```
Tu valides les modications/ajout/suppression:
``` git commit {la liste de tes modifs} -m {ton message} ```
Tu récupères les modification sur le serveur:
``` git pull ```
Si il y a des problème de merge collision de modification sur un fichier tu les corriges et tu les commit.
``` git commit {la liste de tes modifs} -m {ton message} ```
Tu les envois sur le serveur:
``` git push ```

#Astuces

Pour commit toutes les modifications avec message
``` git commit -am '{mon message} ```
Pour ajouter tous les fichiers
``` git add --all ```