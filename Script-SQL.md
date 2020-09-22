CREATE TABLE produit(
   idProduit INT AUTO_INCREMENT,
   libelProduit VARCHAR(50),
   prix VARCHAR(50),
   stock INT,
   image VARCHAR(50),
   popularite INT,
   CONSTRAINT PK_produit PRIMARY KEY(idProduit)
);

CREATE TABLE profil(
   idProfil INT AUTO_INCREMENT,
   libelleProfil INT,
   CONSTRAINT PK_profil PRIMARY KEY(idProfil)
);

CREATE TABLE personnel(
   idPersonnel INT AUTO_INCREMENT,
   nomPersonnel VARCHAR(50),
   prenomPersonnel VARCHAR(50),
   emailPersonnel VARCHAR(50),
   telPersonnel VARCHAR(50),
   mdp VARCHAR(50),
   idProfil INT NOT NULL,
   CONSTRAINT PK_personnel PRIMARY KEY(idPersonnel),
   CONSTRAINT FK_personnel_profil FOREIGN KEY(idProfil) REFERENCES profil(idProfil)
);

CREATE TABLE client(
   idClient INT AUTO_INCREMENT,
   nomClient VARCHAR(50),
   prenomClient VARCHAR(50),
   emailClient VARCHAR(50),
   telClient VARCHAR(50),
   CONSTRAINT PK_client PRIMARY KEY(idClient)
);

CREATE TABLE categorie(
   idCategorie INT AUTO_INCREMENT,
   libelleCategorie VARCHAR(50),
   CONSTRAINT PK_categorie PRIMARY KEY(idCategorie)
);

CREATE TABLE vente(
   idVente VARCHAR(50),
   date_Vente DATE,
   idClient INT NOT NULL,
   idPersonnel INT NOT NULL,
   CONSTRAINT PK_vente PRIMARY KEY(idVente),
   CONSTRAINT FK_vente_client FOREIGN KEY(idClient) REFERENCES client(idClient),
   CONSTRAINT FK_vente_personnel FOREIGN KEY(idPersonnel) REFERENCES personnel(idPersonnel)
);

CREATE TABLE bon_commande(
   idBonCommande INT AUTO_INCREMENT,
   facture TINYINT(1),
   CONSTRAINT PK_bon_commande PRIMARY KEY(idBonCommande)
);

CREATE TABLE comprendre(
   idProduit INT,
   idVente VARCHAR(50),
   quantiter INT,
   CONSTRAINT PK_comprendre PRIMARY KEY(idProduit, idVente),
   CONSTRAINT FK_comprendre_produit FOREIGN KEY(idProduit) REFERENCES produit(idProduit),
   CONSTRAINT FK_comprendre_vente FOREIGN KEY(idVente) REFERENCES vente(idVente)
);

CREATE TABLE appartenir(
   idProduit INT,
   idCategorie INT,
   CONSTRAINT PK_appartenir PRIMARY KEY(idProduit, idCategorie),
   CONSTRAINT FK_appartenir_produit FOREIGN KEY(idProduit) REFERENCES produit(idProduit),
   CONSTRAINT FK_appartenir_categorie FOREIGN KEY(idCategorie) REFERENCES categorie(idCategorie)
);

CREATE TABLE creer(
   idVente VARCHAR(50),
   idBonCommande INT,
   CONSTRAINT PK_creer PRIMARY KEY(idVente, idBonCommande),
   CONSTRAINT FK_creer_vente FOREIGN KEY(idVente) REFERENCES vente(idVente),
   CONSTRAINT FK_creer_bon_commande FOREIGN KEY(idBonCommande) REFERENCES bon_commande(idBonCommande)
);
