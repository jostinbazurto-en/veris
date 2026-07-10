# Firebase para VerisOnline

## 1. Crear proyecto

1. Entra a Firebase Console.
2. Crea un proyecto.
3. Agrega una app web.
4. Copia la configuración `firebaseConfig`.

## 2. Crear archivo `.env`

Copia `.env.example` como `.env` y llena los valores:

```env
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_STORAGE_BUCKET=...
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
```

## 3. Activar Firestore

En Firebase Console, activa Firestore Database.

Para demo rápida puedes usar estas reglas temporales:

```js
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    match /verisonline/{document} {
      allow read, write: if true;
    }
  }
}
```

Estas reglas son solo para demo. Para producción deben protegerse con autenticación real.

## 4. Ejecutar

```bash
npm run dev
```

Cuando Firebase está configurado, usuarios y citas se sincronizan en tiempo real entre computadora y celular.
