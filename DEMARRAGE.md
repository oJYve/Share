cd ~
git clone git@github.com:oJYve/Share.git <NOM_NOUVEAU_PROJET>
cd <NOM_NOUVEAU_PROJET>
composer install
nano .env.local                # DATABASE_URL copié de ~/share/.env.local, base <NOM_NOUVEAU_PROJET>
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
mysqldump -u <UTILISATEUR> -p share > ~/share_dump.sql
mysql -u <UTILISATEUR> -p <NOM_NOUVEAU_PROJET> < ~/share_dump.sql
