# Contenido para Redes — Semana 1

## 📢 Post de LinkedIn

> Copia el texto y reemplaza `[link-repo]` por la URL de tu repositorio.

---

🐦‍🔥 Semana 1 del laboratorio White Fenix — completada.

Estoy construyendo un homelab de infraestructura desde cero para profundizar en Cloud / AI Engineering y Seguridad, y documentando cada paso como un proyecto real.

Esta semana monté la base:

✅ Proxmox VE como hipervisor
✅ pfSense con la red segmentada en 5 VLANs
✅ Firewall que aísla por completo la zona de pentesting
✅ Pi-hole como DNS propio con filtrado (82.000+ dominios)
✅ Nginx Proxy Manager sobre Docker en LXC

Lo más valioso no fue seguir un tutorial, sino resolver los problemas reales que aparecieron en el camino: un firewall que bloqueaba mi propio DNS, routing entre VLANs, contenedores sin resolución de nombres. Cada error está documentado con su causa y su solución.

Todo el detalle (con diagramas y capturas) está en el repo 👇
[link-repo]

#HomeLab #Proxmox #pfSense #Networking #CloudEngineering #DevOps #Cybersecurity

---

### 💡 Sugerencia de titular de LinkedIn

> Aspiracional pero honesto. Elige el que más te encaje:

- `Cloud & AI Engineer en formación | Homelab · Proxmox · Networking · Docker`
- `Construyendo hacia Cloud/AI Engineering | Infraestructura · pfSense · Linux · Automatización`
- `Infrastructure & Automation | Homelab builder · Proxmox · Docker · Seguridad`

---

## ✍️ Borrador de Blog — Semana 1

**Título:** White Fenix Lab, Semana 1 — la base de mi laboratorio de infraestructura

**Estructura sugerida:**

1. **Por qué un homelab.** Qué quiero aprender y por qué construir es mejor que solo estudiar.
2. **El hardware.** Qué equipo elegí y con qué restricciones (16 GB de RAM, un solo servidor).
3. **Por qué Proxmox.** La decisión de hipervisor y qué resuelve.
4. **La arquitectura de red.** El diseño de 5 VLANs, y la decisión clave de aislar la zona de pentesting. *(Inserta aquí el diagrama de red.)*
5. **Los problemas reales.** El firewall bloqueando el DNS, el routing entre VLANs — y cómo los resolví.
6. **Qué sigue.** Adelanto de la Semana 2 (VPN, hardening, backups).

**Tono:** primera persona, honesto sobre los errores. Un post que muestra *cómo piensas resolviendo problemas* vale más que uno que solo lista lo que instalaste.

---

## ✅ Checklist del Día 6

- [ ] Crear el repositorio en GitHub (público, sanitizado)
- [ ] Subir README.md, docs/ e images/
- [ ] Verificar que el .gitignore está antes del primer commit
- [ ] Revisar que no se subió ninguna clave/contraseña real
- [ ] Publicar el post de LinkedIn con el link del repo
- [ ] Actualizar el titular de LinkedIn
- [ ] (Opcional) Publicar el blog con GitHub Pages
