# 📑 Documentation : Mise en place du Data Lake MinIO

Ce document récapitule les étapes d'installation et de configuration du Data Lake local sur **Ubuntu** pour les infrastructures de l'IT Pole d'ONUtech.

---

## 1. Installation du Serveur

Installation de la version **MinIO AIStor** via le paquet debian officiel.

```bash
# Téléchargement du binaire
wget [https://dl.min.io/server/minio/release/linux-amd64/archive/minio_20240321231728.0.0_amd64.deb](https://dl.min.io/server/minio/release/linux-amd64/archive/minio_20240321231728.0.0_amd64.deb)

# Installation du paquet
sudo dpkg -i minio_20240321231728.0.0_amd64.deb
```

## 2. Configuration du Stockage (Ubuntu)

Nous utilisons un dossier spécifique dans `Documents` pour faciliter la gestion visuelle des données.

```bash
# Création du répertoire de données
mkdir -p ~/Documents/minio_data

# Attribution des permissions au service système
sudo chown -R minio-user:minio-user ~/Documents/minio_data
chmod +x /home/otabela-ludovic
chmod +x /home/otabela-ludovic/Documents
```

## 3. Paramétrage des Variables d'Environnement

Configuration des accès et du point de montage des volumes.

**Fichier : `/etc/default/minio`**

```text
MINIO_VOLUMES="/home/otabela-ludovic/Documents/minio_data"
```

**Fichier : `/etc/minio/config.env`**

```text
MINIO_ROOT_USER=ludovic_admin
MINIO_ROOT_PASSWORD=votre_mot_de_passe
MINIO_LICENSE="VOTRE_CLE_DE_LICENCE"
```

## 4. Gestion du Service Système

Commandes pour piloter l'instance MinIO sur le bureau Ubuntu.

```bash
# Prise en compte des modifications
sudo systemctl daemon-reload

# Activation et démarrage
sudo systemctl enable minio
sudo systemctl start minio

# Vérification du statut
sudo systemctl status minio
```

## 5. Automatisation de l'Ingestion (Python)

Mise en place d'un script de surveillance pour synchroniser le dossier `uploads` vers le bucket `raw-data`.

### Installation des dépendances

```bash
pip install minio watchdog
```

### Exécution du script

Le script `datalake.py` effectue un scan des fichiers existants au démarrage, puis surveille les nouveaux fichiers en temps réel (événement `on_created`).

```bash
# Lancement depuis la racine du projet
python3 src/rag/storage/datalake.py
```

---

## Informations de Connexion

- **Interface Web (Console) :** `http://localhost:9001`
- **Point de terminaison API (S3) :** `http://localhost:9000`
- **Bucket Principal :** `raw-data`

---

## exemple de code pour le transite de donnees:

```python
import os
from dotenv import load_dotenv
import time
from minio import Minio
from watchdog.observers import Observer
from watchdog.events import FileSystemEventHandler

load_dotenv()

# --- CONFIGURATION ---
MINIO_URL = os.getenv("MINIO_URL")
ACCESS_KEY = os.getenv("ACCESS_KEY")
SECRET_KEY = os.getenv("SECRET_KEY")
BUCKET_NAME = "raw-data"

# Chemin absolu du dossier à surveiller sur votre Ubuntu
WATCH_DIRECTORY = os.getenv("WATCH_DIRECTORY")

# Initialisation du client MinIO (S3 compatible)
client = Minio(
    MINIO_URL,
    access_key=ACCESS_KEY,
    secret_key=SECRET_KEY,
    secure=False
)

class DataLakeHandler(FileSystemEventHandler):
    """Gestionnaire d'événements pour le système de fichiers"""

    def on_created(self, event):
        # Déclenché lorsqu'un nouveau fichier est créé/copié dans le dossier
        if not event.is_directory:
            self.upload_to_minio(event.src_path)

    def upload_to_minio(self, file_path):
        """Logique d'envoi vers le Data Lake"""
        file_name = os.path.basename(file_path)

        # Pause de sécurité pour garantir que l'écriture du fichier est terminée
        time.sleep(1)

        try:
            print(f"🚀 Traitement de : {file_name}")
            # fput_object copie le fichier local vers le bucket MinIO
            client.fput_object(BUCKET_NAME, file_name, file_path)
            print(f"✅ {file_name} synchronisé avec succès.")

        except Exception as err:
            print(f"❌ Erreur lors de la synchronisation de {file_name} : {err}")

if __name__ == "__main__":
    # Préparation de l'environnement local et distant
    if not os.path.exists(WATCH_DIRECTORY):
        os.makedirs(WATCH_DIRECTORY)

    if not client.bucket_exists(BUCKET_NAME):
        client.make_bucket(BUCKET_NAME)

    handler = DataLakeHandler()

    # Scan initial : Synchronise les fichiers déjà présents avant le lancement
    print(f"🔍 Scan initial de : {WATCH_DIRECTORY}...")
    for filename in os.listdir(WATCH_DIRECTORY):
        path = os.path.join(WATCH_DIRECTORY, filename)
        if os.path.isfile(path):
            handler.upload_to_minio(path)

    # Mise en place de la surveillance en temps réel
    observer = Observer()
    observer.schedule(handler, WATCH_DIRECTORY, recursive=False)

    print(f"\n📡 Surveillance active sur : {WATCH_DIRECTORY}")
    print("💡 En attente de nouveaux fichiers... (Ctrl+C pour arrêter)")

    observer.start()
    try:
        while True:
            time.sleep(1)
    except KeyboardInterrupt:
        observer.stop()
        print("\n🛑 Arrêt de la surveillance.")
    observer.join()
```
