# Compte Rendu - TP1 : Culture DevOps & Conteneurisation avec Docker

## 1. Mesure et Observation (Principe Measurement de CALMS)

### Comparaison de la consommation (`docker stats`)
- **Base de données (`catalog-db`) :** Consomme plus de mémoire RAM et de CPU, notamment au démarrage et lors des opérations d'écriture/lecture.
- **API (`catalog-api`) :** Très économe en ressources (faible empreinte mémoire et CPU quasi nul au repos) grâce à la légèreté du runtime .NET.

### Pourquoi la mesure est-elle importante dans une démarche DevOps ?
Elle permet d'objectiver l'état réel des systèmes, de détecter rapidement les anomalies (fuites mémoire, pics CPU), d'ajuster le dimensionnement de l'infrastructure et de garantir le respect des SLA.

### Pourquoi dissocier un simple ping de port d'un healthcheck applicatif ?
Un ping de port vérifie uniquement qu'un port réseau est ouvert, mais n'assure pas que le service fonctionne. Le healthcheck applicatif (ex: `SELECT 1` ou `/health`) valide la capacité réelle de l'application à traiter des requêtes, évitant de router du trafic vers un conteneur bloqué ou planté[cite: 1, 11].

#### Trois métriques à suivre dans une chaîne DevOps
1. **Utilisation CPU et RAM :** Pour surveiller la charge globale et piloter l'auto-scaling.
2. **Taux d'erreur HTTP et latence :** Pour mesurer la qualité de service et la santé applicative.
3. **Saturation du stockage (Disk I/O) :** Pour éviter les pannes de base de données par manque d'espace disque.

---

## 2. Automatisation et Lean

### En quoi le multi-stage build élimine-t-il les dépendances et réduit-il le gaspillage ?
- **Élimination des dépendances :** La compilation est entièrement gérée par Docker, sans nécessiter l'installation du SDK .NET sur l'hôte ou la CI/CD.
- **Réduction du gaspillage (Lean) :** Seuls les binaires compilés sont intégrés à l'image finale. Le SDK lourd et le cache sont jetés, ce qui allège l'image, accélère les déploiements et réduit l'empreinte disque[cite: 6].

---

## 3. Sécurité

### Pourquoi exécuter l'application avec la directive `USER app` ?
Par défaut, les conteneurs s'exécutent en `root`. L'instruction `USER app` applique le principe du moindre privilège : si l'application est compromise, l'attaquant ne dispose que de droits restreints et ne peut pas modifier le système du conteneur ni attaquer l'hôte.

---

## 4. Analyse d'images

### Comparaison de la taille des images et justification
- **Image SDK (`dotnet/sdk:8.0`) :** ~800-900 Mo (embarque compilateurs, outils CLI et bibliothèques de dev)[cite: 12].
- **Image finale (`aspnet:8.0`) :** ~200 Mo (contient uniquement le runtime pour exécuter le code).
- **Justification :** Le multi-stage build ne conserve que le strict nécessaire pour l'exécution, réduisant la taille de l'image et sa surface d'attaque.