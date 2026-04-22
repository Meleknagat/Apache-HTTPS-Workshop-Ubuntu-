# Apache-HTTPS-Workshop-Ubuntu-
# 🚀 Apache HTTPS Workshop (Ubuntu)

Workshop complet pour installer Apache, créer un site web, générer un certificat SSL auto-signé et configurer HTTPS avec redirection HTTP → HTTPS.

---

# 🎯 Objectif

À la fin de ce workshop vous saurez :

- Installer Apache sur Ubuntu
- Créer un site web simple
- Générer un certificat SSL auto-signé
- Activer HTTPS avec Apache
- Forcer la redirection HTTP → HTTPS
- Tester dans Firefox

---

# 🧠 Architecture

Navigateur (Firefox)
        ↓ HTTP / HTTPS
     Apache Server
        ↓
 /var/www/travail23 (site web)
        ↓
/etc/ssl (certificat SSL)

---

# 📦 1. Installation Apache + OpenSSL

sudo apt update
sudo apt install apache2 openssl -y

Vérifier Apache :

sudo systemctl status apache2

Activer Apache au démarrage :

sudo systemctl enable apache2

---

# 🌍 2. Trouver l’IP du serveur

hostname -I

Exemple :
192.168.56.101

---

# 🌐 3. Créer le site web

sudo mkdir -p /var/www/travail23

Créer la page HTML :

sudo nano /var/www/travail23/index.html

Contenu :

<!DOCTYPE html>
<html>
<head>
    <title>Travail23 Apache</title>
</head>
<body>
    <h1>🚀 Apache fonctionne</h1>
    <p>Test HTTP → HTTPS</p>
</body>
</html>

---

# 🔐 4. Créer certificat SSL auto-signé

sudo mkdir -p /etc/ssl/travail23

sudo openssl req -x509 -nodes -days 365 \
-newkey rsa:2048 \
-keyout /etc/ssl/travail23/travail23.key \
-out /etc/ssl/travail23/travail23.crt

👉 Remplir :
- Country: TN
- State: Sfax
- City: Sfax
- Common Name: IP du serveur (ex: 192.168.56.101)

---

# 📁 5. Fichiers créés

/var/www/travail23/index.html        → site web
/etc/ssl/travail23/travail23.crt     → certificat public
/etc/ssl/travail23/travail23.key     → clé privée
/etc/apache2/sites-available/travail23.conf → config Apache

---

# ⚙️ 6. Activer SSL Apache

Activer module SSL :

sudo a2enmod ssl

Activer redirection HTTP :

sudo a2enmod rewrite

---

# ⚙️ 7. Configuration Apache

sudo nano /etc/apache2/sites-available/travail23.conf

Contenu :

<VirtualHost *:80>
    ServerName _
    DocumentRoot /var/www/travail23

    RewriteEngine On
    RewriteCond %{HTTPS} !=on
    RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
</VirtualHost>

<VirtualHost *:443>
    ServerName _

    DocumentRoot /var/www/travail23

    SSLEngine on
    SSLCertificateFile /etc/ssl/travail23/travail23.crt
    SSLCertificateKeyFile /etc/ssl/travail23/travail23.key
</VirtualHost>

---

# 🔗 8. Activer le site

sudo a2ensite travail23.conf

Désactiver site par défaut (optionnel) :

sudo a2dissite 000-default.conf

---

# 🧪 9. Tester configuration Apache

sudo apache2ctl configtest

Résultat attendu :
Syntax OK

---

# 🔄 10. Redémarrer Apache

sudo systemctl restart apache2

---

# 🌐 11. Test dans le navigateur

HTTP :
http://192.168.56.101

➡ redirection automatique vers HTTPS

HTTPS :
https://192.168.56.101

⚠ Firefox affiche "Not secure" (normal certificat auto-signé)

---

# 🔐 12. Voir certificat dans Firefox

- Ouvrir https://IP
- Cliquer sur cadenas 🔒
- Afficher certificat

---

# 🧪 13. Vérifier redirection

curl -I http://192.168.56.101

Résultat :
HTTP/1.1 301 Moved Permanently
Location: https://...

---

# ❌ 14. Erreurs fréquentes

SSL not working → a2enmod ssl oublié
config error → apache2ctl configtest
page not found → mauvais DocumentRoot
HTTPS not secure → certificat auto-signé
IP inaccessible → firewall / réseau VM

---

# 🔐 15. Sécurité

.crt = certificat public ✔
.key = clé privée ❌ (ne jamais partager)

---

# 🚀 16. Améliorations possibles

- Let’s Encrypt (certificat réel gratuit)
- Domaine personnalisé
- HTTPS sans warning
- Multi-sites Apache (virtual hosts)
- Docker version du projet

---

# 🎉 FIN DU WORKSHOP

Vous avez maintenant :

✔ Serveur Apache opérationnel  
✔ Site web fonctionnel  
✔ HTTPS auto-signé  
✔ Redirection HTTP → HTTPS  
✔ Test complet dans Firefox  
