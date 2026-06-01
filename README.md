# UD10: Servidor de fitxers amb Samba

**Requisits:** Zorin OS i Windows 11.

---

## 1. Instal·lació i Usuaris
* **Samba:** Instal·lar el servei i buidar `/etc/samba/smb.conf`.
* **Directoris:** Crear `/srv/samba/publica` i `/srv/samba/compartida` (Propietari: `root`, Grup: `sambashare`, Permisos: `770`).
* **Usuaris:** Crear `samba1`, `samba2` i `samba3` (sense login local, grup `sambashare`) i afegir-los a Samba.

## 2. Accés Públic Anònim
* **Configuració:** `/srv/samba/publica` accessible per a tothom en mode **només lectura** sense autenticació.
* **Validació:** Comprovar la sintaxi del fitxer amb la comanda `testparm`.

## 3. Carpetes Personals
* **Configuració:** Permetre l'accés privat de cada usuari al seu directori `home` amb permisos de lectura i escriptura.
* **Validació:** Comprovar-ho amb l'usuari `usuari1`.

## 4. Unitats Compartides i Restriccions
* **Permisos a `/srv/samba/compartida`:**
  * `usuari1`: Lectura i escriptura (R/W).
  * `usuari2`: Només lectura (R).
  * `usuari3`: Accés denegat.
* **Filtre (Veto):** Bloquejar l'accés a fitxers amb extensió `.zip` i verificar la restricció des del client Windows.

## 5. Connexió Windows 11 ⇆ Zorin OS
* **Client Linux:** Instal·lar el paquet `python3-smbc` a Zorin OS.
* **Compartició Windows:** Compartir una carpeta en mode lectura des de Windows 11.
* **Validació:** Accedir correctament al recurs de Windows des de l'explorador de fitxers de Zorin OS.
