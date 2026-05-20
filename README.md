# tkanalyzer - TikTok Analyzer Pro

Analyseur de profils TikTok propulsé par l'IA avec données réelles.

## 🚀 Fonctionnalités

### Analyse Réelle des Profils TikTok
- **API RapidAPI Integration** : Récupération des données réelles depuis TikTok (abonnés, likes, vues, bio, avatar, statut vérifié)
- **Auto-remplissage** : Les métriques sont automatiquement remplies avec les données de l'API
- **Fallback intelligent** : Fonctionne avec ou sans clé RapidAPI (données manuelles en fallback)

### Intelligence Artificielle
- **Groq API** : Analyse IA ultra-rapide avec Llama 3.3 70B
- **Recommandations personnalisées** : Stratégie de contenu, audience cible, potentiel viral
- **Estimation de revenus** : Basée sur les données réelles du profil
- **Chat interactif** : Posez des questions sur l'analyse

### Interface Utilisateur
- **Mode sombre/clair** : Basculez entre les thèmes
- **Design responsive** : Fonctionne sur mobile et desktop
- **Résultats en temps réel** : Visualisation immédiate des analyses
- **Historique local** : Vos clés API sont stockées localement

## 📋 Prérequis

1. **Clé API Groq** (obligatoire) : [Obtenir gratuitement](https://console.groq.com/api-keys)
2. **Clé API RapidAPI** (optionnelle mais recommandée) : [Voir les APIs TikTok](https://rapidapi.com/search/tiktok)

## 🔧 Configuration

### 1. Ouvrir l'application
Ouvrez simplement le fichier `Qwen_html_20260520_sc9uxwg5a.html` dans votre navigateur.

### 2. Configurer les APIs
1. Cliquez sur "Config" en haut à droite
2. Entrez votre clé API Groq (commence par `gsk_`)
3. (Optionnel) Entrez votre clé RapidAPI pour les données TikTok réelles
4. Sélectionnez le modèle IA souhaité
5. Cliquez sur "Sauvegarder"

### 3. Tester les clés
Cliquez sur "Tester les clés" pour vérifier que vos APIs fonctionnent correctement.

## 📊 Utilisation

1. **Entrez un profil** : Saisissez un @username ou une URL TikTok
2. **Analyse automatique** : 
   - Avec RapidAPI : Les données réelles sont récupérées automatiquement
   - Sans RapidAPI : Remplissez manuellement les métriques (optionnel)
3. **Consultez les résultats** :
   - Vue d'ensemble : Audience, engagement, recommandations
   - Viralité : Facteurs de croissance identifiés
   - Revenus : Estimations Creator Fund et sponsors
4. **Discutez avec l'IA** : Posez des questions dans le chat pour approfondir

## 🛠️ APIs Supportées

### Groq API
- **Modèles** : Llama 3.3 70B, Llama 3.1 8B, Qwen3 32B
- **Limites** : RPM: 30-60, TPM: 6K-12K selon le modèle
- **Usage** : Analyse IA et génération de recommandations

### RapidAPI - TikTok All-in-One
- **Endpoint** : `tiktok-all-in-one.p.rapidapi.com`
- **Données** : Followers, following, likes, vidéos, bio, avatar, vérification
- **Prix** : Plans gratuits disponibles (vérifier sur RapidAPI)

## ⚠️ Notes Importantes

- **Données locales** : Toutes vos clés et données sont stockées localement dans le navigateur
- **Pas de backend** : L'application fonctionne entièrement côté client
- **Limites API** : TikTok ne fournit pas d'API officielle publique, les données peuvent être limitées
- **Estimations** : Les revenus sont des estimations basées sur les standards du secteur

## 🔒 Confidentialité

- Aucune donnée n'est envoyée à nos serveurs (il n'y en a pas !)
- Les clés API sont stockées dans le localStorage de votre navigateur
- Vous pouvez effacer toutes les données via le lien en bas de page

## 📝 Licence

Usage personnel et éducatif uniquement.

## 🤝 Support

Pour toute question ou amélioration, n'hésitez pas à contribuer !