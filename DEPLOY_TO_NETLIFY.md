Déploiement rapide sur Netlify

Options :
1) Drag & drop
   - Aller sur https://app.netlify.com/drop
   - Glisser/déposer le dossier `pixel__flow` (ou un zip) dans l'interface
   - Netlify crée automatiquement le site avec HTTPS (Let's Encrypt)

2) Depuis un dépôt Git (recommandé)
   - Initialiser git dans le dossier local :
     git init
     git add .
     git commit -m "Initial site"
   - Créer un repo GitHub et push
   - Dans Netlify : New site -> Import from Git -> connect GitHub -> sélectionner le repo -> Deploy
   - Netlify active automatiquement HTTPS et applique `_headers`/`netlify.toml` lors du déploiement

Post-déploiement (sécurité)
- Vérifier que Netlify a activé HTTPS (site reachable via https://)
- Activer Cloudflare en proxy (optionnel) pour WAF et rate-limiting
- Si vous voulez, je peux vous guider pour activer Cloudflare Turnstile et/ou migrer les scripts inline pour une CSP stricte without 'unsafe-inline'.

Tests recommandés
- Contrôler la réception d'un email via le formulaire (envoyer un test depuis le formulaire)
- Vérifier les headers dans la réponse (Strict-Transport-Security, X-Frame-Options)
- Examiner le site via https://observatory.mozilla.org/ ou https://securityheaders.com/ pour un audit rapide
