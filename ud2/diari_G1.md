# Diari Pràctica G1 – Instal·lació de Nextcloud i domini de confiança

- **Alumne:** Juan Medina Sanchis
- **Assignació:** Port `8090`, projecte `nc-Medina`, admin `tecno10`, domini `nc10.taller.local`

## 1. Eixida de `docker compose config --quiet && echo 'compose OK'`

```bash
docker compose config --quiet && echo 'compose OK'
# Pega ací l'eixida de la validació (sense contrasenyes)
```

## 2. Eixida de `docker compose ps`

```bash
docker compose ps
# Pega ací l'estat dels serveis app i db
```

## 3. Eixida de `occ status`

```bash
docker compose exec -u www-data app php occ status
# Pega ací l'eixida d'occ status (installed: true i versió)
```

## 4. Missatge de domini no fiable i sortida de `trusted_domains`

```bash
docker compose exec -u www-data app php occ config:system:get trusted_domains
docker compose exec -u www-data app php occ config:system:set trusted_domains 2 --value=nc10.taller.local
# Pega ací el missatge d'accés no fiable i la sortida de trusted_domains
```

## 5. Captures (`ud2/capturas/`)

- Login / estat / domini de confiança (substitueix pels noms reals en `ud2/capturas/` sense contrasenyes):
  ![Captura G1](capturas/g1-login.png)

## 6. Respostes (a-e)

- **a)** Què significa `"${NC_PORT}:80"` al `compose.yml`? Mapeja el port `NC_PORT` (`8090` en la meua variació) de la màquina amfitriona/MV cap al port `80` (HTTP) del contenidor `app` de Nextcloud.
- **b)** On queden guardats els fitxers que pujaràs i per què sobreviuen si s'elimina el contenidor? Es guarden en els volums persistents de Docker (com `nextcloud` en `/var/www/html` i `./compartit`) fora del sistema de fitxers efímer del contenidor, per la qual cosa es mantenen si s'elimina o recrea el contenidor.
- **c)** Per què `db` i `app` comparteixen la contrasenya de la base de dades i d'on la lligen? `app` necessita la mateixa contrasenya d'usuari de base de dades que `db` per a autenticar-se i connectar-se a MariaDB; ambdós serveis la lligen de les variables d'entorn definides al fitxer local `.env` (que no es puja a Git).
- **d)** Per què `.env` no es puja a Git? Perquè conté credencials i dades sensibles locals (com contrasenyes de base de dades i administrador) i ha d'estar exclòs mitjançant `.gitignore`.
- **e)** Per què té Nextcloud la protecció de dominis de confiança? Per previndre atacs de *Host Header injection* i assegurar que Nextcloud només accepta peticions des de noms de domini o adreces explícitament permeses a `trusted_domains`.

## 7. Estat final

Nextcloud i MariaDB en marxa amb la variació assignada (`nc-Medina`, port `8090`, admin `tecno10`, domini `nc10.taller.local`), domini de confiança configurat, captures a `ud2/capturas/` i sense contrasenyes ni fitxer `.env` al repositori.
