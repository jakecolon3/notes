Comandi SQL per l'esercitazione Hotelify.

```sql
CREATE TABLE Utente(
    Username STRING PRIMARY KEY,
    DataNascita DATE NOT NULL,
    DataRegistrazione DATE NOT NULL,
    Nome STRING NOT NULL,
    Cognome STRING NOT NULL,
    CHECK (DataRegistrazione - DataNascita >= 18*365),
);

CREATE TABLE Hotel(
    Codice NUMERIC(9) PRIMARY KEY,
    Nome STRING NOT NULL,
    Latitudine SMALLINT NOT NULL
        CHECK (Latitudine BETWEEN -90 AND 90),
    Longitudine SMALLINT NOT NULL
        CHECK (Longitudine BETWEEN -90 AND 90),
    InizioCheckIn TIME NOT NULL,
    FineCheckIn TIME NOT NULL,
    InizioCheckOut TIME NOT NULL,
    FineCheckOut TIME NOT NULL,
    Proprietario STRING REFERENCES Utente(Username) NOT NULL
);

CREATE TABLE Stanza(
    Numero INTEGER NOT NULL,
    Hotel NUMERIC(9) REFERENCES Hotel(Codice) NOT NULL,
    Capienza SMALLINT NOT NULL
        CHECK (Capienza > 0),
    NumeroBagni INTEGER NOT NULL
        CHECK (NumeroBagni >= 0),
    Costo DECIMAL(10, 2) NOT NULL
        CHECK (Costo >= 0),
    Piano INTEGER NOT NULL,
    Accessibile BOOLEAN NOT NULL,
    PRIMARY KEY (Numero, Hotel)
);

CREATE TABLE Prenotazione(
    NumeroPrenotazione NUMERIC(9) PRIMARY KEY,
    Arrivo DATETIME NOT NULL,
    Partenza DATETIME NOT NULL,
    NumeroPosti INTEGER NOT NULL
        CHECK (NumeroPosti > 0),
    Utente STRING REFERENCES Utente(Username) NOT NULL,
    CHECK (Arrivo <= Partenza)
);


CREATE TABLE Recensione(
    Prenotazione NUMERIC(9) FOREIGN KEY REFERENCES Prenotazione(NumeroPrenotazione) NOT NULL,
    Voto INTEGER NOT NULL
        CHECK (Voto BETWEEN 0 AND 10),
    Data DATE NOT NULL,
    Commento VAR CHAR(2000)
);

CREATE TABLE PrenotaStanza(
    Prenotazione NUMERIC(9) REFERENCES Prenotazione(Codice)
        ON DELETE CASCADE,
    NumeroStanza INTEGER,
    HotelStanza NUMERIC(9),
    PRIMARY KEY (Prenotazione, NumeroStanza, StanzaHotel),
    FOREIGN KEY (NumeroStanza, HotelStanza) REFERENCES Stanza(Numero, Hotel)
);

CREATE TRIGGER CapienzaPrenotazione
    ON Prenotazione
    BEFORE INSERT
    REFERENCING (
        Prenotazione,
        PrenotaStanza
    )
    WHEN SUM(
        SELECT Stanza.Capienza FROM
            PrenotaStanza PS
                JOIN Prenotazione P
                    ON P.Codice = PS.Prenotazione
                JOIN Stanza S
                    ON (
                        NumeroStanza = S.Numero,
                        HotelStanza = S.Hotel
                    )
    ) < INSERTED.NumeroPosti
    AS throw_error("Capienza insufficiente");

CREATE TRIGGER RecensionePost
    ON Recensione
    BEFORE INSERT
    FOR EACH ROW
    -- REFERENCING NEW Recensione AS new
    WHEN EXISTS
        SELECT *
        FROM Prenotazione P
        WHERE P.Partenza > new.Data AND
            new.Prenotazione = P.NumeroPrenotazione
    AS BEGIN
        throw_error()
    END;

CREATE TRIGGER NoProprietario
    ON Recensione
    BEFORE INSERT
    FOR EACH ROW
    WHEN EXISTS
        SELECT *
        FROM Prenotazione P
        JOIN PrenotaStanza S
            ON P.NumeroPrenotazione = S.Prenotazione
        JOIN Hotel H
            ON S.StanzaHotel = H.Codice
        WHERE P.Utente = H.Proprietario AND
            new.Prenotazione = P.NumeroPrenotazione
    AS BEGIN
        throw_error()
    END;
```
