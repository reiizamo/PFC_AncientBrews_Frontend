# Ancient Brews · Frontend

Cliente de **Ancient Brews**, aplicación multiplataforma para la gestión de campañas y personajes de rol de mesa (D&D 5e, SRD 5.2.1). Un único código Flutter para la app **Android** y la versión **web**, que consume la API REST del backend.

Repositorio de la API: [PFC_AncientBrews_Backend](https://github.com/reiizamo/PFC_AncientBrews_Frontend.git)

## Integrantes
- Asier Fernández Zamora
- Samuel Afonso Ramos

## Stack
| Tecnología | Versión / uso |
|---|---|
| Flutter | 3.50.3 (canal stable) |
| Dart | Incluido con Flutter |
| dio | Peticiones HTTP, envío del token JWT y gestión de errores |
| shared_preferences | Sesión local |
| provider | Gestión del estado (sesión, campaña activa, personaje) |
| flutter_test | Tests de widgets y lógica |
| Despliegue web | Render (sitio estático) |

## Requisitos
- Flutter SDK 3.50.3 o superior (`flutter doctor` sin errores para Android y web)
- Android Studio con un emulador Android
- Google Chrome o Mozilla Firefox

## Configuración
URL de la API: <RELLENAR>

## Ejecución en local
```bash
flutter pub get                                  # descarga dependencias
flutter run -d emulator-5554                     # Android (id del emulador: flutter devices)
flutter run -d chrome                            # Web en Chrome
flutter run -d web-server --web-port 8080        # Web: abrir http://localhost:8080 en Firefox
```

## Tests
```bash
flutter test
```

## Build
```bash
flutter build apk      # APK de Android
flutter build web      # Versión web (salida en build/web)
```

## Estructura
```
lib/
├── models/      Modelos de datos (personaje, campaña, objeto...)
├── services/    Cliente dio y llamadas a la API
├── providers/   Estado de la app con Provider
├── screens/     Pantallas
├── widgets/     Componentes reutilizables
└── utils/       Constantes y utilidades
```

## Enlaces
- Tablero Trello: https://trello.com/b/jn24dy0V/proyecto-final-curso
- Versión web desplegada (Render): <RELLENAR>

## Atribución
Esta obra incluye material procedente del documento de referencia del sistema 5.2.1 ("SRD 5.2.1") de Wizards of the Coast LLC, disponible en https://www.dndbeyond.com/srd. La licencia sobre el SRD 5.2.1 se concede de acuerdo con la licencia internacional de atribución/reconocimiento 4.0 de Creative Commons, disponible en https://creativecommons.org/licenses/by/4.0/legalcode.