# Documentación Técnica

## Diagrama de Arquitectura
```mermaid
graph TD
    A[ClinicAPI] -->|HTTP| B[PatientCodeService]
    A --> C[Archivo patients.txt]
```

## Endpoints Principales
| Método | Endpoint                | Descripción                  |
|--------|-------------------------|------------------------------|
| POST   | /api/patients           | Crear paciente con código    |
| GET    | /api/patients/{ci}      | Obtener paciente por CI      |
| GET    | /api/patientcode/generate | Generar código (MT-123456) |
