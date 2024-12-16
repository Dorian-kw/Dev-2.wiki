## Code du projet
[Code sur la partie parking](https://github.com/guignome54/devII-2024/blob/main/classes/Parking.py)

[Code sur les emplacements](https://github.com/guignome54/devII-2024/blob/main/classes/Emplacement.py)
## 1. Parking.calculate_tarif(duration)
Calcule le coût total pour une durée donnée.

### PRE :

- duration est une instance de datetime.timedelta.
- duration doit être positive (au moins 1 seconde).
### POST :

- Retourne un float représentant le coût total calculé : self.tarif * heures_totales.
- Ne modifie pas l'état du parking ou des véhicules.
### RAISES :

- TypeError : Si duration n'est pas une instance de datetime.timedelta.
- ValueError : Si duration est négative ou nulle.

## 2. Parking.register_payment(amount, method="carte")
Enregistre un paiement.

### PRE :

- amount est un float strictement positif.
- method est une chaîne parmi : "carte", "espèces", "mobile".
### POST :

- Ajoute un dictionnaire avec les informations du paiement à self.payements.
- Affiche un message confirmant l'enregistrement du paiement.
### RAISES :

- ValueError : Si amount est négatif ou nul, ou si method n’est pas valide.

## 3. Emplacement.manage_emplacement(vehicule)
Gère l'occupation ou la libération d'une place de parking.

### PRE :

- vehicule est une instance valide de la classe Vehicule.
- Si la place est occupée, le véhicule doit correspondre à celui déjà garé.
### POST :

- Change l'état de la place (is_available) et de l'attribut vehicule.is_parked.
- Affiche un message indiquant si le véhicule s’est garé ou a quitté la place.
### RAISES :

- ValueError : Si vehicule n'est pas valide.
- PermissionError : Si un véhicule essaie de quitter une place qu'il n'occupe pas.

## 4. Parking.add_emplacement(type)
Ajoute un nouvel emplacement au parking.

### PRE :

- type est une chaîne décrivant le type d'emplacement ("regular", "handicap", "moto").
### POST :

- Augmente la capacité totale du parking (self.capacity) de 1.
- Ajoute un nouvel objet Emplacement à self._emplacements.
### RAISES :

- ValueError : Si type n’est pas un type valide d’emplacement.

## 5. Parking.remove_emplacement(emplacement_id)
- Supprime un emplacement du parking.

### PRE :

- emplacement_id est un entier correspondant à un index valide dans self._emplacements.
- L’emplacement à supprimer doit être libre (is_available=True).
### POST :

- Diminue la capacité totale du parking (self.capacity) de 1.
- Supprime l’emplacement spécifié de self._emplacements.
### RAISES :

- ValueError : Si emplacement_id est invalide ou si l’emplacement est occupé.