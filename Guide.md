" GUIDE PROJET " 

# ETAPE1 : Cloner le projrt depuis Github 

git clone https://github.com/Manuel-h3/PROJET_CARREFOUR.git 
cd PROJET_CARREFOUR

# ETAPE  CREER UN FICHIER .env 



# ETAPE3 Lancer avec Docker 

docker-compose up --build
 
# Appliquer les migrations 

docker-compose exec web python manage.py migrate

# SuperUser 

docker-compose exec web python manage.py createsuperuser

# Test django 

docker-compose exec web python manage.py test

# Guide de collaboration 

# ETAPE 1  Créer ta branche personnelle

git checkout -b nom_de_la_branche

# ETAPE2 SYNCHRONISER LE CODE AVANT DE TRAVAILLER 

git pull origin main

# ETAPE 3 Enregistrer et envoyer le travail 

git add .
git commit -m "Description claire de la modification"
git push origin prenom_tache

# ETAPE4 CREER PULL Requests 

Va sur GitHub → “Pull Requests”

Clique New Pull Request

Choisis ta branche → compare avec main

Ajoute une description → Créer la PR

# ETAPE5 FUSION ET MISE A JOUR 

git checkout main
git pull origin main

docker-compose up -d

# Synchro 


Pour éviter les conflits :

Toujours exécuter git pull origin main avant toute modification.

Ne jamais modifier directement la branche main.

Communiquer avant de fusionner des PR importantes.

Si un conflit apparaît :
git status
git merge main
