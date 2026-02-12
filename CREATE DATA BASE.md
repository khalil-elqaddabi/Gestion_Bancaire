
# **2. Base de données & SQL**


## **A. Structure et Manipulation** :
---
###  **1. Écrivez le script SQL de création des 4 tables (Client,   Compte, Transaction, Conseiller).**

### **solution :**

```sql

CREATE TABLE Client (
id INT PRIMARY KEY AUTO_INCREMENT,

fname VARCHAR(50),

lname VARCHAR(50),

phone VARCHAR(50),

conseiller_matricule VARCHAR(50),

FOREIGN KEY (conseiller_matricule) REFERENCES Conseiller(matricule)

);

  
  
  

CREATE TABLE Compte (

iban VARCHAR(34) PRIMARY KEY,

solde DECIMAL(10,2),

type ENUM('Épargne', 'Courant'),

client_id INT,

FOREIGN KEY (client_id) REFERENCES Client(id)

);

  
  

CREATE TABLE Transactions (

id INT PRIMARY KEY AUTO_INCREMENT,

montant DECIMAL(10,2),

date_transaction DATETIME DEFAULT CURRENT_TIMESTAMP,

iban VARCHAR(34),

FOREIGN KEY (iban) REFERENCES Compte(iban)

);
```

___
### **2. Écrivez 3 requêtes INSERT :**
#### **|a| 1 Conseiller .**

```sql
INSERT INTO Conseiller (name, matricule) VALUES ('khalil', 'A 11');
```

#### **|b| 1 Client.**

```sql
INSERT INTO Client (fname, lname, phone, conseiller_matricule) VALUES ('rede', 'jhon',0635022101, 'A 11');
```


####  **|c| 1 Compte.**

```sql
INSERT INTO Compte (iban, solde, `type`, client_id) VALUES ('vcc12', 200010.12,'Courant', 1);
```


#### **|d| 1 Transaction.** 

```sql
INSERT INTO `Transactions` (montant, `iban`) VALUES (1050, 'vcc12');
```


---
### **3. Écrivez 3 requêtes SELECT :**

- **1. Toutes les transactions**
 
```sql
SELECT * FROM Transactions;
```


- **2. les clients par nom**

```sql
SELECT * FROM Client
ORDER BY lname ASC;
```


- **les comptes épargne.**

```sql
SELECT * FROM Compte
WHERE type = 'Épargne';
```


---
### **4.Écrivez 3 requêtes UPDATE :**

- **1. Changer le téléphone d'un client**
```sql
UPDATE Client
SET phone = '0635022101'
WHERE id = 1;
```

- **modifier un solde**
```sql
UPDATE Compte
SET solde = 200100
WHERE iban = 'vcc12';

```


- **renommer un conseiller**
```sql
UPDATE Conseiller
SET name = 'khalil'
WHERE matricule = 'A11';

```


---
### **5. Écrivez 3 requêtes DELETE**


- **Supprimer une transaction erronée**
```sql
DELETE FROM Transactions
WHERE id = 2;
```


- **un compte spécifique**
```sql
DELETE FROM Compte
WHERE iban = 'cs11q';
```


- **un client**
```sql
DELETE FROM Client
WHERE id = 2;
```

---
### **6.Écrivez 3 requêtes ALTER TABLE**

- **1. Ajouter une colonne 'Adresse' au client**
```sql
ALTER TABLE Client
ADD COLUMN adresse VARCHAR(255);
```

- **changer le type de 'Solde'**
```sql
ALTER TABLE Compte
MODIFY COLUMN solde DECIMAL(10,2);

```


- **ajouter une colonne 'Statut' au compte**
```sql
ALTER TABLE Compte
ADD COLUMN statut varchar(50);

```

---
### **7.Écrivez la commande pour supprimer la table Conseiller**


```sql
DROP TABLE Conseiller;
```
