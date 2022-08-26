## Synchronisation

- La synchronisation doit permettre à plusieurs devices d’utiliser les mêmes données (historique, rêgles, etc)
- La synchronisation doit être possible sur tout type de client (mobile, desktop…)
- Selon le type de client, le mode d’appairage peut changer (QRCode sur mobile, phrase sur desktop…)
- Le service de synchronisqtion doit fonctionner sans données personnelles

## Serveur

- Une quantité absolument minimale de données doit être stockée sur le serveur
- Strictement aucune information personnelle ne doit être stockée sur le serveur
- L’app back doit fonctionner sur le plus petit serveur possible (en Go pour la performance ?)

## Idées

L’authentification se fait via une phrase secrête composée par l’application (back ou front). Cette phrase secrête est générée à partir d’éléments de noms de recette végé ou végane. Exemples :

- `Soupe-d'asperges-à-la-mozzarella-et-au-cumin-sauce-béarnaise`
- `Chou-farci-de-morbier-aux-girolles-et-aux-cinq-épices-du-terroir`
- `Tourte-de-tofu-aux-noix-et-à-la-sauge-façon-grand-mère`

Risque d’attaque brute-force. Pour s’en prémunir :

- Rate-limiting et blocages d’IP
- Conditionner l’appairage à une acceptation sur le device titulaire du compte ou un devices déjà appairés
- Garder privés tous les mots utilisés dans la génération de phrases secrêtes
