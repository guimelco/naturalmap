# NaturalMap — Servidor offline para parques naturales

Stack: PostgreSQL 14 + PostGIS 3 · FastAPI · Nginx · Jetson Nano (Ubuntu 18.04 / JetPack 4.x)

## Estructura

```
naturalmap/
├── db/
│   ├── migrations/
│   │   └── 001_initial_schema.sql   # Esquema completo PostGIS
│   └── seeds/
│       └── 001_sierra_gorda.sql     # Datos de ejemplo
├── api/
│   ├── main.py                      # FastAPI — endpoint de exportación
│   └── requirements.txt
├── scripts/
│   ├── 00_system_deps.sh            # Dependencias del sistema
│   ├── 01_postgres.sh               # Instalación y configuración de PostgreSQL
│   ├── 02_ssl_cert.sh               # Certificado TLS auto-firmado
│   ├── 03_api.sh                    # Instalar y activar la API
│   └── 04_nginx.sh                  # Configurar Nginx como reverse proxy HTTPS
├── nginx/
│   └── naturalmap.conf              # Configuración Nginx
├── systemd/
│   └── naturalmap-api.service       # Servicio systemd para la API
└── .github/
    └── workflows/
        └── deploy.yml               # Deploy automático a la Nano vía SSH
```

## Bring-up rápido (en la Jetson Nano)

```bash
git clone https://github.com/TU_ORG/naturalmap.git
cd naturalmap
chmod +x scripts/*.sh
sudo scripts/00_system_deps.sh
sudo scripts/01_postgres.sh
sudo scripts/02_ssl_cert.sh
sudo scripts/03_api.sh
sudo scripts/04_nginx.sh
```

La API queda disponible en `https://IP_DE_LA_NANO/api/`.

## Endpoint principal

```
GET /api/tours/{slug}/package
```

Devuelve el `tour.json` completo listo para descargar en la PWA.
