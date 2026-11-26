# Contratos JSON Canónicos — Firebase Firestore

Fixtures de referencia compartidos entre **Android** e **iOS** para validar que ambos clientes leen y respetan exactamente el esquema definido en [firebase-data-contract.md](../architecture/firebase-data-contract.md).

- `_documentId` representa `document.documentID` / `DocumentSnapshot.id` en Firestore (no es un campo persistido salvo en casos legados tolerados por lectura).
- En `users` y `friendships`, los campos `createdAtEpochMillis` / `updatedAtEpochMillis` representan el instante del `Timestamp` nativo de Firestore en milisegundos desde Unix epoch.
- En Android se validan automáticamente en `FirebaseDataContractTest`. En iOS pueden usarse equivalentes con `Decodable` o tests sobre diccionarios Firestore.
