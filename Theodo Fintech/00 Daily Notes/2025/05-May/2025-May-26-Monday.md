# Aujourd'hui
- **Ce que j'ai fait hier :**
	- ✅ Rebasing pour l'execution des virements différé et récurrent
	- ✅ RDP EPIC Gestion des virements
	- ✅ Challenge de la conception par Eric et Manuel ?
	- ✅ Question sur différents edge-case de gestion de la programmation (Victoire)
		- Gestion des dates de report de la prochaine occurence
		- Que faire lors de la mise en pause d'une programmation si l'on dépasse la programmation
		- Lorsque l'on modifie une programmation, comment est calculé la date de la prochaine occurence ?
- **Ce que je vais faire aujourd'hui :**
	- [ ] Tester la création de virements en local 
		- [ ] Difficulté à tester en local car le flux de création de compte n'est pas fonctionnel de bout en bout.
	- [ ] Commencer le ticket de récupération de virements récurrents / différé
		- [ ] **CRON** :
			- [ ] Test d'intés + compléter les tests unitaires
			- [ ] Partie infra (application dédiée pour lancer le CRON)


## Cas d'erreurs de la création d'un virement
- 🟠 compte inexistant : 500 erreur de foreign key (compte n'existe pas en base)
- 🟠 bénéficiaire inexistant : 500 erreur de foreign key (bénéficiaire n'existe pas en base)
- ✅ pas la balance nécessaire : 400 
- Création d'un virement SEPA INST :
	- Premier : `Account does not support sepa_sct_inst scheme: could not emit debit` (problème de typage côté CBS)
	- 
	- Erreur lors de la création d'un transferOrder
	- ![[CleanShot 2025-05-26 at 18.26.21@2x.png]]
	- Problème dans le contrat d'interface : `ITransactionSctInstSettledDebitApiDto` car `bookingDate` peut être `null` ce qui n'est pas écrit dans le contrat d'interface.
		- Avant on était en `SETTLED` de base sur la requête de création d'un virement instantané -> plus maintenant donc il faut changer le contrat d'interface (qui n'a plus de `bookingDate`)