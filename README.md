# Grupo Dabroy Motos ERP GT v4

Versión configurada para Guatemala.

## Incluye

- Moneda GTQ / símbolo Q
- IVA 12%
- Zona horaria America/Guatemala
- Formato es-GT
- Clientes con NIT/DPI/dirección/municipio/departamento
- Motocicletas con placa, VIN, motor, km, CC
- Inventario con costos/precios en quetzales
- Mano de obra con precios base GT
- Firebase + IndexedDB + Sync offline
- Login básico
- PWA

## Probar

```bash
npm install
npm run dev
```

## Firebase

Pega tu configuración en `src/config/firebaseConfig.js`.
Activa Authentication Email/Password y Anonymous si quieres modo invitado.

## Deploy

```bash
npm run build
firebase deploy
```
