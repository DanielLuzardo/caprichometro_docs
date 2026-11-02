# Creación y Ciclo de Caprichos — Caprichómetro

Este documento describe la validación desacoplada, la construcción inmutable y la persistencia de las dudas de votación en Caprichómetro.

---

## 1. Esquema del Flujo

```text
[ CapriceScreen (Formulario) ]
       │
       ▼ (Chain of Responsibility)
[ Chain: NotBlankValidator ──> MinLengthValidator ──> DifferentOptionsValidator ]
       │
       ▼ (Validación superada)
[ Caprice.Builder ] ──── Construye modelo inmutable validando campos obligatorios
       │
       ▼
[ SaveCapriceUseCase ] ──> [ FirestoreCapriceRepository ]
                                       │
                                       ▼ (db.collection("caprices").add)
                       [ Persistencia en Firestore ]
                       (userId, type, question, answer1, answer2, timestamp)
                                       │
                                       ▼
                       [ Navegación inmediata a ActivePollScreen ]
```

---

## 2. Patrones de Diseño Aplicados

1. **Chain of Responsibility (`Validator<T>`):** Cada validador comprueba una regla concreta (`NotBlankValidator` verifica presencia $\to$ `MinLengthValidator` longitud mínima $\to$ `DifferentOptionsValidator` que ambas opciones difieran) y delega al siguiente elemento de la cadena.
2. **Builder (`Caprice.Builder`):** Construye la entidad inmutable `Caprice` garantizando que todos los invariantes (pregunta no vacía, dos opciones obligatorias) se satisfacen antes de instanciarla.
