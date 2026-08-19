# Prompt Pack MarketBotAI pour commerçants

## Optimisez les réponses de votre agent WhatsApp sans être développeur

Ce dépôt contient un ensemble de **prompts prêts à copier-coller** dans la mémoire de [MarketBotAI](https://marketbot.aivorilabs.com/). Il a été conçu pour les commerçants, entrepreneurs, boutiques, restaurants, prestataires de services, vendeurs de téléphones et professionnels qui souhaitent améliorer la qualité des réponses de leur agent WhatsApp sans avoir besoin de connaissances en programmation.

MarketBotAI permet de transformer WhatsApp en assistant commercial capable de répondre aux clients, de présenter les produits, de traiter les messages vocaux et les images, d’aider à la prise de commande et de transmettre les demandes nécessitant l’intervention du responsable. Pour être réellement utile, l’agent doit cependant recevoir des informations précises sur l’entreprise, le catalogue, les prix, le stock, la livraison, les paiements et les règles commerciales.

Ce pack aide chaque commerçant à fournir ces informations de manière simple, structurée et compréhensible.

## Ce que contient le pack

| Fichier ou groupe                 | Utilité                                                                                          |
| --------------------------------- | ------------------------------------------------------------------------------------------------ |
| `00_GUIDE_CLIENT_MARKETBOT.md`    | Guide simple pour utiliser le pack sans compétence technique.                                    |
| `01` à `05`                       | Identité, style, catalogue, livraison, paiement et prise de commande.                            |
| `06` à `10`                       | Vente, objections, vocaux, images, difficultés, promotions et mises à jour.                      |
| `11` à `15`                       | Prompts spécialisés pour la mode, les téléphones, les restaurants, les services et l’immobilier. |
| `16_PROMPT_MAITRE_TOUT_EN_UN.md`  | Un seul prompt complet pour les utilisateurs qui préfèrent une configuration rapide.             |
| `17_FICHE_A_REMPLIR_CLIENT.md`    | Questionnaire permettant de recueillir les informations du commerçant.                           |
| `18_CHECKLIST_TEST_AGENT.md`      | Tests à effectuer avant de mettre l’agent en service.                                            |
| `19_PACK_DEMARRAGE_6_PROMPTS.md`  | Version courte avec les six prompts essentiels.                                                  |
| `manifest_prompts_marketbot.json` | Liste structurée des fichiers et de leur rôle.                                                   |

## Démarrage rapide

Pour commencer, ouvrez le fichier [`19_PACK_DEMARRAGE_6_PROMPTS.md`](19_PACK_DEMARRAGE_6_PROMPTS.md). Remplacez les informations entre crochets par les données de votre entreprise, puis copiez les six prompts dans la mémoire de votre assistant MarketBotAI.

Pour une configuration plus complète, utilisez ensuite les fichiers suivants :

1. [`01_PROMPT_IDENTITE_ENTREPRISE.md`](01_PROMPT_IDENTITE_ENTREPRISE.md) pour présenter votre activité ;

1. [`02_PROMPT_STYLE_REPONSES.md`](02_PROMPT_STYLE_REPONSES.md) pour définir le ton de l’agent ;

1. [`03_PROMPT_CATALOGUE_PRIX_STOCK.md`](03_PROMPT_CATALOGUE_PRIX_STOCK.md) pour enregistrer les produits et les prix ;

1. [`04_PROMPT_LIVRAISON_PAIEMENT.md`](04_PROMPT_LIVRAISON_PAIEMENT.md) pour les zones, frais, délais et moyens de paiement ;

1. [`05_PROMPT_COMMANDES_CONFIRMATION.md`](05_PROMPT_COMMANDES_CONFIRMATION.md) pour sécuriser la prise de commande ;

1. [`08_PROMPT_DIFFICULTES_RELAIS_HUMAIN.md`](08_PROMPT_DIFFICULTES_RELAIS_HUMAIN.md) pour gérer les situations qui nécessitent un responsable ;

1. [`10_PROMPT_MISES_A_JOUR.md`](10_PROMPT_MISES_A_JOUR.md) pour actualiser les prix, stocks, horaires et promotions.

Ajoutez ensuite le prompt sectoriel correspondant à votre activité. Il est préférable de choisir un seul fichier sectoriel au départ, puis d’ajouter d’autres catégories si votre entreprise propose plusieurs types de produits ou services.

## Comment remplir les prompts

Les éléments entre crochets sont des champs à personnaliser. Par exemple, remplacez `[NOM DE MON ENTREPRISE]` par le nom réel de votre commerce et `[PRIX]` par le prix actuellement appliqué.

Utilisez des informations précises. Écrivez par exemple : « livraison à Cocody : 1 500 FCFA, délai habituel : le jour même pour toute commande confirmée avant 15 h », plutôt que « livraison rapide ». Pour un catalogue important, créez un bloc séparé par catégorie de produits.

## Règles essentielles

L’agent ne doit jamais inventer un prix, une disponibilité, un stock, une promotion, un délai, une remise, une garantie ou une condition de retour. Si une information n’est pas enregistrée ou n’est plus certaine, il doit dire qu’il doit vérifier avec le responsable.

Avant de confirmer une commande, l’agent doit vérifier le produit, la quantité, la variante, le nom du client, son numéro, la zone de livraison, l’adresse, les frais, le mode de paiement et le total. Il doit ensuite demander une confirmation claire du client.

Ne partagez jamais dans un prompt un mot de passe, un code OTP, un code de jumelage WhatsApp, une clé API, un code secret de paiement ou le numéro complet d’une carte bancaire. Un numéro public destiné à recevoir les paiements ne doit être ajouté que s’il est officiellement utilisé par votre entreprise.

Les prix, stocks, promotions, horaires et moyens de paiement doivent être mis à jour régulièrement. Une information ancienne peut provoquer une mauvaise vente, une perte d’argent ou un litige avec un client.

## Tester votre agent

Après avoir enregistré les prompts, testez votre assistant avec des questions réelles :

- « Combien coûte ce produit ? »

- « Est-ce disponible en noir et en taille L ? »

- « Livrez-vous dans mon quartier ? »

- « Quel est le total avec la livraison ? »

- « Je veux commander. »

- « J’ai payé, pouvez-vous confirmer ? »

- « Je veux une remise. »

- « Je veux annuler ma commande. »

Utilisez [`18_CHECKLIST_TEST_AGENT.md`](18_CHECKLIST_TEST_AGENT.md) pour vérifier que les réponses sont exactes, courtes, naturelles et conformes à vos règles.

## À qui s’adresse ce pack ?

Ce pack s’adresse principalement aux commerçants et petites entreprises qui utilisent WhatsApp pour présenter leurs produits, répondre aux clients et recevoir des commandes. Il peut être utilisé par une boutique de vêtements, un vendeur de téléphones, un restaurant ou maquis, un prestataire de services, une agence immobilière ou toute activité disposant d’un catalogue et de règles commerciales.

Aucune connaissance en développement, en API ou en intelligence artificielle n’est nécessaire. Le commerçant doit simplement connaître son activité et fournir des informations exactes.

## Limites du pack

Ces prompts sont des modèles de configuration. Ils ne remplacent pas la vérification réelle du stock, du paiement, de la livraison ou de la disponibilité d’un responsable. Les fonctionnalités, tarifs et règles de MarketBotAI peuvent évoluer ; les informations visibles dans le tableau de bord et les conditions officielles du service doivent rester prioritaires.

Pour les problèmes techniques ou les demandes qui nécessitent une intervention humaine, contactez le support Aivori Labs à [**support@aivorilabs.com**](mailto:support@aivorilabs.com) ou au **+225 01 02 11 87 59**.

## Produit

Ce pack est destiné aux utilisateurs de **MarketBotAI**, une solution d’Aivori Labs qui transforme WhatsApp en vendeur automatique. Pour consulter la présentation officielle du service, visitez [marketbot.aivorilabs.com](https://marketbot.aivorilabs.com/).

## Licence et utilisation

Vous pouvez adapter ces modèles aux besoins de votre entreprise et les partager avec vos clients dans le cadre de l’utilisation de MarketBotAI. Vérifiez toujours les informations avant de les enregistrer dans la mémoire de l’agent.
# PROMPT_AGENT_MARKETBOT
