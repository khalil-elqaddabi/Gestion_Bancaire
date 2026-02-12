


# **Niveau Simple (Sélection et Filtre) :**




- **1. Afficher le nom et prénom de tous les clients classés par ordre alphabétique.**

```sql
SELECT lname, fname

FROM `Client`

ORDER BY fname ASC, lname ASC;
```

---

- **2. Lister tous les comptes dont le solde est supérieur à 5000 €.**


```sql
SELECT *

FROM Compte

WHERE solde > 5000;
```

---

- **3. Afficher les IBAN des comptes de type "Épargne".**

```sql
SELECT iban

FROM `Compte`

where type = 'Épargne'

```


---

- **4.Récupérer les transactions effectuées entre le 01/01/2024 et le 31/12/2024**

```sql
SELECT *

FROM `Transactions`

where date_transaction

BETWEEN '01-01-2024' AND '31-12-2024'
```

---

- **5.Afficher le numéro de téléphone du client ayant l'ID numéro 10.**

```sql
SELECT phone

FROM `Client`

where id = 10
```

---
---

# **Niveau Moyen (Jointures) :**

-  **1. Afficher le nom du client en face de chaque numéro d'IBAN (2 tables).**

```sql
SELECT c.fname, c.lname, cp.iban

FROM `Client` c

JOIN `Compte` cp ON c.id = cp.client_id;
```


---

-  **2.Lister toutes les transactions (montant et date) appartenant au client "Jean Dupont" (3 tables)**

```sql
SELECT t.montant, t.date_transaction

FROM `Transactions` t

JOIN `Compte` cp ON t.iban = cp.iban

JOIN Client c ON cp.client_id = c.id

WHERE c.fname = 'Jean'

AND c.lname = 'Dupont';
```


- **3.Afficher la liste des clients gérés par le conseiller dont le matricule est 'C001'**

```sql
SELECT c.fname, c.lname

FROM `Client` c

JOIN Conseiller cs ON c.conseiller_matricule = cs.matricule

WHERE cs.matricule = 'C001';
```


-  **4.Lister les comptes (IBAN) ayant effectué au moins une transaction d'un montant supérieur à 1000 €**


```sql
SELECT DISTINCT cp.iban

FROM `Compte` cp

JOIN `Transactions` t ON cp.iban = t.iban

WHERE t.montant > 1000;
```


---
**5.Afficher les noms des clients qui possèdent un compte de type "Courant".**

```sql
SELECT DISTINCT c.lname, c.fname

FROM `Client` c

JOIN `Compte` cp ON c.id = cp.client_id

WHERE cp.`type` = 'Courant';
```