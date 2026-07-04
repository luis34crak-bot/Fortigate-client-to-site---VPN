# 🔐 VPN Client-to-Site con FortiGate en GNS3

## 📌 Descripción

En este laboratorio implemento una **VPN Client-to-Site** utilizando un firewall **FortiGate** en GNS3. El objetivo es permitir que un cliente remoto (Windows) se conecte de forma segura a una red interna a través de un túnel **IPsec**.

---

## 🎯 Objetivos

- Configurar una VPN Client-to-Site en FortiGate
- Permitir el acceso remoto a una red LAN interna
- Validar la conectividad entre redes mediante `ping` y `tracert`
- Simular un entorno real con ISP y firewall

---

## 🧱 Topología

```
Cliente VPN (Windows)  →  ISP  →  FortiGate  →  LAN Interna
```

---

## 🌐 Direccionamiento IP

| Dispositivo | Red |
|-------------|-----|
| Cliente VPN | `10.10.10.0/24` |
| WAN (ISP - FortiGate) | `7.84.2.0/24` |
| LAN Interna | `7.84.3.0/24` |

---

## ⚙️ Configuración

### 🔹 FortiGate

- Configuré una VPN IPsec en modo Client-to-Site
- Utilicé autenticación mediante Pre-Shared Key
- Creé un usuario local para acceso remoto
- Asigné un rango de direcciones IP para clientes VPN
- Configuré políticas de firewall para permitir el tráfico VPN ↔ LAN

### 🔹 Cliente (Windows)

- Configuré FortiClient para conectarse al FortiGate
- Utilicé las credenciales creadas en el firewall
- Verifiqué la asignación de IP dentro del rango VPN

---

## 🧪 Pruebas de Conectividad

### ✔️ Verificación de IP

```
ipconfig
```
*[image]*

### ✔️ Conectividad con la red interna

```
ping 7.84.3.1
```
*[image]*

### ✔️ Ruta del tráfico

```
tracert 7.84.3.1
```
*[image]*

---

## 🔍 Resultados

- El cliente VPN obtuvo una dirección IP del rango configurado
- Se logró comunicación con la red LAN interna
- El tráfico fue redirigido correctamente a través del túnel VPN

---

## 🧠 Conclusión

En este laboratorio demuestro cómo una VPN Client-to-Site permite a un usuario remoto acceder de forma segura a una red interna mediante el uso de IPsec, garantizando la confidencialidad y la integridad del tráfico.

---

## 🚀 Herramientas Utilizadas

- GNS3
- FortiGate VM
- Windows 10
- FortiClient
