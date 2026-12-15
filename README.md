# Projecte Intermodular ASIX - VerdiaRoute Logistics S.L.

## 📋 Descripció del Projecte
Disseny i desplegament integral de la infraestructura IT segura i d'alta disponibilitat per a **VerdiaRoute Logistics S.L.**, una empresa fictícia dedicada a la logística sostenible i distribució de paqueteria.

L'arquitectura implementa segmentació de xarxa mitjançant VLANs, tallafocs perimetral amb VPN, emmagatzematge redundant (RAID 5 + LVM + NAS), serveis web balancejats, gestió centralitzada d'identitats (Active Directory), bastionat (*hardening*) i un pla de recuperació davant de desastres.

## 👥 Equip de Desenvolupament
* **[Nom i Cognoms Integrant 1]** - Arquitectura de Xarxa i Seguretat Perimetral
* **[Nom i Cognoms Integrant 2]** - Sistemes Operatius, Active Directory i Emmagatzematge
* **[Nom i Cognoms Integrant 3]** - Serveis Web, Bases de Dades i Automatització

## 🗂️ Estructura del Repositori
* `/docs`: Diagrames de topologia física i lògica (Draw.io) i documentació tècnica.
* `/scripts`: Scripts d'automatització (Bash/PowerShell) per a còpies de seguretat, desplegament i *hardening*.
* `/configs`: Fitxers de configuració dels serveis (Nginx, HAProxy, Netplan, Samba, etc.).
* `/app`: Codi font de l'aplicació web (portal de seguiment d'enviaments i gestió d'estocs) gestionada amb PM2/systemd.

## 🌐 Esquema de Xarxa Resumit (`verdiaroute.local`)
* **VLAN 10 (DMZ):**
`10.10.10.0/24` - Servidors Web (`WEB-01`, `WEB-02`)
* **VLAN 20 (Dades):** `10.10.20.0/24` - Base de Dades i NAS (`DB-NAS-01`)
* **VLAN 30 (LAN):** `10.10.30.0/24` - Controlador de Domini (`DC-01`) i Equips d'Oficina
* **VLAN 99 (VPN):** `10.10.99.0/24` - Accés remot segur per a treballadors i flota
