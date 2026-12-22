<div align="center">

<img src="docs/assets/banner.svg" alt="ERP · PyQt6" width="100%">

### Avance del proyecto ERP de ventas del curso de Python POO (mayo 2024)

![Estado](https://img.shields.io/badge/estado-archivado_may_2024-6e7781?style=for-the-badge)
![Python](https://img.shields.io/badge/python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyQt6](https://img.shields.io/badge/GUI-PyQt6-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

---

## 📑 Índice
- [Qué es](#-qué-es)
- [Avance](#-avance)
- [Cómo correrlo](#-cómo-correrlo)
- [Estructura](#-estructura)
- [Para Claude y otras IAs](#-para-claude-y-otras-ias)
- [Licencia](#-licencia)

## 🎯 Qué es
Primer avance del ERP de ventas del curso de POO: un menú principal con PyQt6 que abre ventanas de usuarios, clientes, productos, ventas y reportes sobre una base SQLite (`erp_sales.db`). La versión final del proyecto está en la carpeta `ERP/` del repo `OOP`.

## ✅ Avance
Según `avances.txt`:

| Hecho | Faltaba |
|---|---|
| Menú principal con login de admin y logout | Conectar cada función con la base de datos |
| Cada ventana en su propio archivo | Roles para abrir menús distintos |
| Funciones de cada ventana definidas | Un menú por rol |

```mermaid
flowchart LR
  M[main.py<br/>Menú principal] --> U[Usuarios]
  M --> V[Ventas]
  M --> C[Clientes]
  M --> P[Productos]
  M --> R[Reportes]
  U & V & C & P & R --> DB[(erp_sales.db)]
```

## 🚀 Cómo correrlo
```bash
pip install PyQt6
python3 checar.py        # ventana de login de prueba
python3 mainPruebas.py   # prueba de clases y tablas
```
> `main.py` importa `ventana_4`, que no está en el repo (solo quedó su `.pyc` en la historia), así que no arranca tal cual.

## 🗂️ Estructura
| Archivo | Qué es |
|---|---|
| `main.py` | Menú principal que abre las ventanas |
| `*_managment_window.py` · `reporting_window.py` · `ventana_1.py` | Ventanas de usuarios, clientes, productos, ventas y reportes |
| `classes.py` · `mainPruebas.py` | Clases (User, etc.) y creación de tablas |
| `checar.py` · `MultipleScreens.py` | Pruebas de login y de varias pantallas |
| `erp_sales.db` | Base SQLite (usuarios, clientes, productos, ventas) |
| `avances.txt` | Lo hecho y lo pendiente |

## 🤖 Para Claude y otras IAs
Lee `MAPA.md` y `CLAUDE.md`. Proyecto viejo: no lo reorganices.

## 📄 Licencia
Sin licencia: trabajo de clase. © 2024 Carlos Emiliano Escamilla Garibay.
