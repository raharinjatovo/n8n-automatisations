# Automatisations n8n

12 workflows n8n pour une petite entreprise, et un sous-workflow partagé pour l’envoi des e-mails. Exportés depuis n8n 3.6.8.

Chaque workflow est documenté sur son canevas : but, mise en service, statuts et points d’attention.

## Workflows

| Fichier | Workflow | Description |
|---|---|---|
| [`00-notify-envoyer-un-email.json`](workflows/00-notify-envoyer-un-email.json) | Notify: envoyer un e-mail | Sous-workflow d'envoi d'e-mails partagé par les 12 autres, pour régler SMTP et adresses à un seul endroit. Entrées : destinataire (vide = équipe), sujet, texte, origine. Sorties : ok, erreur. Garde les envois ratés. |
| [`01-capturer-et-relancer-les-prospects.json`](workflows/01-capturer-et-relancer-les-prospects.json) | 01. Capturer et relancer les prospects | Enregistre chaque prospect du formulaire ou d'une publicité, prévient l'équipe et confirme la réception, puis relance au plus 3 fois ceux qui ont donné leur accord. But : ne laisser aucune demande sans suite. Dépend de Notify et de 12. |
| [`02-traiter-les-factures.json`](workflows/02-traiter-les-factures.json) | 02. Traiter les factures | Lit les factures PDF reçues par e-mail ou déposées à la main, en extrait les données par l'IA, les contrôle et les range dans la table factures. But : éviter la saisie et les doublons. Ne paie rien. Dépend de Notify et de 12. |
| [`03-rendez-vous-et-appels-manques.json`](workflows/03-rendez-vous-et-appels-manques.json) | 03. Rendez-vous 24 h/24 et appels manqués | Prend les rendez-vous en ligne en contrôlant les créneaux, crée une tâche et envoie un SMS après un appel manqué, et rappelle chaque rendez-vous dans les 24 h. But : ne perdre aucun client hors horaires. Dépend de Notify et de 12. |
| [`04-whatsapp-et-messenger.json`](workflows/04-whatsapp-et-messenger.json) | 04. WhatsApp et Messenger | Répond par l'IA aux messages WhatsApp et Messenger à partir de la table base_connaissances, et passe la main à une personne si besoin. But : répondre vite sans rien inventer. Dépend de Notify et de 12. |
| [`05-synchroniser-les-outils.json`](workflows/05-synchroniser-les-outils.json) | 05. Synchroniser CRM, tableurs et outils métier | À chaque vente reçue, met à jour la fiche client, crée une tâche, inscrit la vente et prévient l'équipe, sans doublon. But : ne plus recopier une vente dans plusieurs outils. Alimente les rapports (10). Dépend de Notify et de 12. |
| [`06-lire-et-classer-des-documents.json`](workflows/06-lire-et-classer-des-documents.json) | 06. Lire et classer des documents | Lit les PDF et textes déposés par formulaire, les résume par l'IA, choisit un dossier et les inscrit au registre documents. But : retrouver un document et savoir quoi en faire sans le relire. Dépend de Notify et de 12. |
| [`07-relancer-devis-et-impayes.json`](workflows/07-relancer-devis-et-impayes.json) | 07. Relancer devis et impayés | Relance par e-mail les devis et factures échus à 3 et 10 jours, puis confie le dossier à l'équipe à 20 jours. But : être payé plus vite sans oublier de client. Suivi dans la table creances. Dépend de Notify et de 12. |
| [`08-trier-la-boite-mail.json`](workflows/08-trier-la-boite-mail.json) | 08. Trier la boîte mail | Classe et résume chaque nouvel e-mail par l'IA, puis envoie à l'équipe un brouillon à relire. But : répondre plus vite et repérer les urgences. N'envoie jamais rien à l'expéditeur. Dépend de Notify et de 12. |
| [`09-suivre-stocks-et-commandes.json`](workflows/09-suivre-stocks-et-commandes.json) | 09. Suivre stocks et commandes | Compare chaque commande reçue au stock, puis crée un bon de travail ou une tâche de réapprovisionnement. But : ne jamais promettre un article absent et garder un stock juste. Dépend de Notify et de 12. |
| [`10-rapports-automatiques.json`](workflows/10-rapports-automatiques.json) | 10. Rapports automatiques | Envoie chaque lundi à 8 h les ventes et la publicité de la semaine passée, par canal, comparées à la semaine d'avant. But : savoir où investir sans préparer de tableau. Lit les ventes du workflow 05. Dépend de Notify et de 12. |
| [`11-creer-et-publier-du-contenu.json`](workflows/11-creer-et-publier-du-contenu.json) | 11. Créer et publier du contenu | Transforme une idée en texte Facebook et en script vidéo par l'IA, puis publie le texte après accord par e-mail. But : publier régulièrement sans perdre le contrôle. Rien ne part sans validation. Dépend de Notify et de 12. |
| [`12-surveiller-et-reparer.json`](workflows/12-surveiller-et-reparer.json) | 12. Surveiller et réparer les workflows | Note chaque échec des autres workflows, relance une fois les pannes passagères et alerte l'équipe pour le reste. But : qu'aucune panne ne passe inaperçue. Dépend de Notify et de la clé API n8n. |

## Installation

1. **Créez les 16 tables** ci-dessous dans n8n (Data Tables), avec les mêmes noms et types de colonnes. `tables.json` contient la même liste.
2. **Importez les workflows**, en commençant par `00` puis `12` : menu du workflow, puis « Import from File ».
3. **Vérifiez les liens** : une nouvelle installation donne de nouveaux identifiants aux tables, et parfois aux workflows. Resélectionnez la table dans chaque nœud Data Table, le workflow Notify dans chaque nœud qui l’appelle, et le workflow 12 dans le réglage « Error Workflow » des workflows 01 à 11.
4. **Connectez vos comptes** et remplissez les valeurs `<__PLACEHOLDER_VALUE__…__>`. La note jaune de chaque workflow donne la liste.
5. **Publiez** Notify, puis 12, puis les autres.

## Tables

| Table | Colonnes |
|---|---|
| `base_connaissances` | `sujet` (string), `contenu` (string), `actif` (boolean) |
| `commandes` | `reference` (string), `client` (string), `email` (string), `lignes` (string), `statut` (string), `detail` (string) |
| `contacts` | `email` (string), `nom` (string), `telephone` (string), `entreprise` (string), `source` (string), `besoin` (string), `statut` (string), `consentement` (boolean), `etape_relance` (number), `prochaine_relance` (date) |
| `contenus` | `reference` (string), `idee` (string), `titre` (string), `texte` (string), `script_video` (string), `statut` (string), `lien` (string) |
| `conversations` | `message_id` (string), `canal` (string), `contact_id` (string), `nom` (string), `question` (string), `reponse` (string), `statut` (string), `motif` (string) |
| `creances` | `numero` (string), `type` (string), `client` (string), `email` (string), `montant` (number), `echeance` (date), `statut` (string), `niveau_relance` (number), `derniere_relance` (date) |
| `depenses_pub` | `jour` (date), `canal` (string), `depense` (number), `clics` (number), `prospects` (number) |
| `documents` | `fichier` (string), `type_document` (string), `dossier` (string), `emetteur` (string), `date_document` (string), `resume` (string), `donnees` (string), `statut` (string), `lien` (string) |
| `emails_tries` | `message_id` (string), `expediteur` (string), `sujet` (string), `categorie` (string), `brouillon` (string), `statut` (string) |
| `factures` | `cle_unique` (string), `fournisseur` (string), `siren` (string), `numero` (string), `date_facture` (string), `date_echeance` (string), `montant_ht` (number), `montant_tva` (number), `montant_ttc` (number), `devise` (string), `statut` (string), `motif` (string), `fichier` (string), `expediteur` (string) |
| `journal_erreurs` | `workflow_id` (string), `workflow_nom` (string), `execution_id` (string), `execution_url` (string), `noeud` (string), `message` (string), `type_erreur` (string), `statut` (string) |
| `journal_notifications` | `destinataire` (string), `sujet` (string), `contenu` (string), `origine` (string), `statut` (string), `erreur` (string) |
| `rendez_vous` | `creneau` (string), `debut` (date), `nom` (string), `email` (string), `telephone` (string), `motif` (string), `statut` (string), `rappel_envoye` (boolean) |
| `stock` | `sku` (string), `designation` (string), `quantite` (number), `seuil_alerte` (number) |
| `taches` | `titre` (string), `detail` (string), `reference` (string), `origine` (string), `echeance` (date), `statut` (string) |
| `ventes` | `reference` (string), `client` (string), `email` (string), `produit` (string), `montant` (number), `canal` (string), `date_vente` (date) |

## À savoir

- Les fichiers ne contiennent ni identifiant de connexion, ni donnée de client. Les comptes sont à connecter dans n8n.
- Les workflows ont été testés avec des données d’exemple et des réponses simulées, pas encore avec les vrais services (IA, SMTP, IMAP, WhatsApp, Facebook, Twilio).
- Les webhooks n’ont pas de mot de passe. Ajoutez une authentification avant de les rendre publics.
