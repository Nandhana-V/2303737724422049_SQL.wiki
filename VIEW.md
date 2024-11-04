# CREATE VIEW
CREATE VIEW PharmacistDetails AS
SELECT p.PharmacistID, p.Name, ph.PharmacyName, ph.Location
FROM Pharmacists p
LEFT JOIN Pharmacies ph ON p.PharmacyID = ph.PharmacyID;