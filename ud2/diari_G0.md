# Diari Pràctica G0 – Preparar la MV (Docker Engine + Compose)

- **Alumne:** Juan Medina Sanchis
- **Assignació:** Port `8090`, projecte `nc-Medina`, admin `tecno10`, domini `nc10.taller.local`

## 1. Eixida de `curl` (clau/repositori Docker)
sudo curl -fsSL [https://download.docker.com/linux/ubuntu/gpg](https://download.docker.com/linux/ubuntu/gpg) -o /etc/apt/keyrings/docker.asc y sudo chmod a+r /etc/apt/keyrings/docker.asc.
## 2. Eixida de `systemctl status docker --no-pager`
sudo systemctl status docker --no-pager y Active: active (running).
## 3. Eixida de `docker run --rm hello-world` (sense `sudo`)
sudo usermod -aG docker $USER, newgrp docker, docker run --rm hello-world y Hello from Docker!.
## 4. Captures (`ud2/capturas/`)

- `docker version` / `docker compose version`:
  ![Estat de Docker](capturas/docker-status.png)
  ![Eixida curl](capturas/curl.png)
- `hello-world`:
  ![Eixida hello-world](capturas/hello-world.png)

## 5. Pregunta: Què diferència `docker run` de `docker compose up`?

`docker run` crea i arranca un únic contenidor a partir d'una imatge passant-li les opcions directament per línia d'ordres (ideal per a proves ràpides o contenidors aïllats). En canvi, `docker compose up` llig un fitxer declaratiu (`compose.yaml` o `docker-compose.yml`) per a crear i orquestrar un o diversos serveis/contenidors juntament amb les seues xarxes, volums i configuració.

## 6. Estat final

Màquina virtual preparada amb Docker Engine i Docker Compose operatius, usuari afegit al grup `docker` per executar ordres sense `sudo`, captures en `ud2/capturas/` (`curl.png`, `docker-status.png` i `hello-world.png`) i sense contrasenyes ni fitxers `.env`.