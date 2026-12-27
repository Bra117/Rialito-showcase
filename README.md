<p align="center">
  <img src="icon.png" width="96" alt="Rialito" />
</p>

<h1 align="center">Rialito</h1>

<p align="center">
  Gestor de finanzas personales pensado para Venezuela: metas de ahorro, patrimonio neto,<br/>
  plan por periodo de cobro, gastos multi-moneda, deudas, inversiones cripto (DCA) y tasas en tiempo real (BCV, Binance P2P, Euro).
</p>

<p align="center">
  <a href="https://rialito.webtrader.trade/?v=3">🔗 Sitio del proyecto</a> ·
  <a href="https://rialito.webtrader.trade/app/">📱 Probar la app en la web</a> ·
  <a href="https://rialito-app.webtrader.trade">👥 Página para usuarios</a>
</p>

> 🔒 **El código fuente de este proyecto es privado.** Este repositorio es una vista general (arquitectura, funciones, capturas) para portafolio. El código está disponible bajo solicitud en una entrevista.

---

## Capturas reales de la app

<p align="center">
  <img src="screenshots/inicio.png" width="195" alt="Inicio y Patrimonio" />
  <img src="screenshots/gastos.png" width="195" alt="Gastos y Distribución" />
  <img src="screenshots/plan.png" width="195" alt="Plan de gastos" />
  <img src="screenshots/tasas.png" width="195" alt="Tasas de Cambio y Conversor" />
</p>

## Qué hace

- **Inicio, Patrimonio & Próximos 30 días**: balance neto consolidado en Dólares (tasa Binance P2P) y Bolívares, tarjeta de compromisos próximos a vencer, registro rápido (`+`) y asistente financiero interactivo (Buhorro).
- **Plan de gastos por periodo de cobro**: reparte tu ingreso en **Hogar, Transporte, Personal y Ocio**, adaptado a cobro **Mensual, Quincenal o Semanal**, con sugerencias inteligentes de topes y cálculo exacto de libre por día.
- **Gastos Fijos, Esporádicos & Comercios**: conversión dinámica en 5 monedas (**BCV, Euro, Binance P2P, Banco y Bolívares**), pagos parciales (*"En proceso"*), plantillas rápidas, búsqueda/filtros, escaneo de tickets con cámara (OCR), lista de compras inteligente e inflación por producto.
- **Metas de ahorro & Auto-préstamos**: seguimiento de metas con aporte sugerido, rescate desde ahorros propios sin perder visibilidad de liquidez y celebración de avances.
- **Inversiones cripto & Modo Recuperación**: portafolio con precio promedio, **simulador de recompra (DCA)**, alertas de venta al alza (≥ precio objetivo), pérdidas por comisión P2P y prioridad automática de recuperación ante pérdidas.
- **Préstamos & Deudas ("Me deben" / "Debo")**: abonos parciales, fechas límite, recordatorios y registro automático en el historial financiero.
- **Tasas en tiempo real & Exportación**: actualización automática de BCV, Euro y Binance P2P con historial gráfico, conversor rápido, simulador de devaluación y exportación mensual en **PDF** y **CSV**.
- **Seguridad & Respaldo en la nube**: desbloqueo biométrico o por PIN cifrado, cuenta opcional con **historial de hasta 5 versiones de respaldo** en PostgreSQL y recuperación de contraseña por correo.

## Arquitectura

Aplicación móvil y web (**Flutter**) con funcionamiento offline-first en el dispositivo y sincronización opcional con backend propio (**Node.js + Express + PostgreSQL**):

- **App**: Flutter (Android APK + Web), persistencia local con `SharedPreferences` y `flutter_secure_storage`, OCR con Google ML Kit, widgets de inicio en Android (`home_widget`), notificaciones locales (`awesome_notifications`) y gráficos (`fl_chart`).
- **Backend**: API REST en Node.js + Express + PostgreSQL con autenticación JWT, límite de payload por ruta, backups versionados (últimas 5 versiones) y proxy resiliente para Binance P2P.
- **Infraestructura**: Ubuntu VPS con Nginx, PM2, HTTPS y Cloudflare; landing pública y política de privacidad en `rialito-app.webtrader.trade`.

## Stack técnico

`Flutter` · `Dart` · `Node.js` · `Express` · `PostgreSQL` · `Nginx` · `PM2` · `Provider` · `Workmanager` · `Google ML Kit` · `AdMob`

---

<p align="center">Desarrollado por <a href="https://www.linkedin.com/in/airan-bracamonte">Airan Bracamonte</a></p>
