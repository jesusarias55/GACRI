# Diagrama relacional de la base de datos GACRI

Modelo relacional generado a partir de [`schema_postgres.sql`](./schema_postgres.sql). Las tablas muestran sus columnas y claves (`PK`, `FK` y `UK`); las conexiones representan las relaciones entre ellas.

```mermaid
erDiagram
    USUARIOS {
        int id PK
        varchar cedula UK
        varchar nombres
        varchar apellidos
        varchar correo UK
        varchar password_hash
        varchar rol
        boolean activo
        timestamptz created_at
        timestamptz updated_at
    }

    JORNADAS {
        int id PK
        varchar nombre
        varchar tipo
        date fecha
        time hora_inicio
        time hora_fin
        varchar ubicacion
        int responsable_id FK
        varchar estado
        boolean activa
        timestamptz created_at
        timestamptz updated_at
    }

    ASISTENCIAS {
        int id PK
        int usuario_id FK
        int jornada_id FK
        varchar estado
        timestamptz hora_registro
        text observaciones
        timestamptz created_at
        timestamptz updated_at
    }

    JUSTIFICATIVOS {
        int id PK
        int asistencia_id FK
        text motivo
        varchar soporte_url
        varchar estado
        int revisado_por FK
        text comentario_revision
        timestamptz fecha_solicitud
        timestamptz fecha_revision
        timestamptz updated_at
    }

    COMUNICADOS {
        int id PK
        varchar titulo
        text contenido
        int autor_id FK
        varchar prioridad
        timestamptz fecha_publicacion
        timestamptz fecha_expiracion
        boolean activo
        timestamptz created_at
        timestamptz updated_at
    }

    MENSAJES {
        int id PK
        int remitente_id FK
        int destinatario_id FK
        varchar asunto
        text mensaje
        timestamptz fecha_envio
        boolean leido
        timestamptz fecha_lectura
    }

    NOTIFICACIONES {
        int id PK
        int usuario_id FK
        varchar tipo
        varchar titulo
        text mensaje
        varchar referencia_tabla
        int referencia_id
        boolean leido
        timestamptz fecha_creacion
    }

    CATEGORIAS_INCIDENCIAS {
        int id PK
        varchar nombre UK
        text descripcion
        boolean activo
        timestamptz created_at
    }

    INCIDENCIAS {
        int id PK
        varchar codigo_ticket UK
        varchar titulo
        text descripcion
        varchar ubicacion
        int categoria_id FK
        int reportado_por FK
        int asignado_a FK
        varchar prioridad
        varchar estado
        text comentario_resolucion
        timestamptz fecha_reporte
        timestamptz fecha_cierre
        timestamptz updated_at
    }

    HISTORIAL_INCIDENCIAS {
        int id PK
        int incidencia_id FK
        int usuario_id FK
        text comentario
        varchar estado_anterior
        varchar estado_nuevo
        timestamptz fecha_actualizacion
    }

    AUDITORIA_SISTEMA {
        bigint id PK
        varchar tabla_nombre
        varchar operacion
        int registro_id
        jsonb datos_anteriores
        jsonb datos_nuevos
        varchar usuario_bd
        timestamptz fecha_evento
    }

    USUARIOS ||--o{ JORNADAS : responsable
    USUARIOS ||--o{ ASISTENCIAS : registra
    JORNADAS ||--o{ ASISTENCIAS : incluye
    ASISTENCIAS ||--o{ JUSTIFICATIVOS : justifica
    USUARIOS o|--o{ JUSTIFICATIVOS : revisa
    USUARIOS ||--o{ COMUNICADOS : redacta
    USUARIOS ||--o{ MENSAJES : envia
    USUARIOS ||--o{ MENSAJES : recibe
    USUARIOS ||--o{ NOTIFICACIONES : recibe
    CATEGORIAS_INCIDENCIAS ||--o{ INCIDENCIAS : clasifica
    USUARIOS ||--o{ INCIDENCIAS : reporta
    USUARIOS o|--o{ INCIDENCIAS : tiene_asignadas
    INCIDENCIAS ||--o{ HISTORIAL_INCIDENCIAS : registra
    USUARIOS o|--o{ HISTORIAL_INCIDENCIAS : actualiza
```

## Notas

- `UK` indica unicidad. En `usuarios.correo` y `categorias_incidencias.nombre`, la unicidad se aplica sin distinguir mayúsculas y minúsculas.
- `asistencias` tiene una restricción única compuesta por `(jornada_id, usuario_id)`.
- `notificaciones.referencia_tabla` y `referencia_id` forman una referencia polimórfica y no tienen una FK declarada.
- `auditoria_sistema.registro_id` identifica registros de distintas tablas; no tiene una FK declarada.
- Las relaciones opcionales (`o|`) corresponden a claves foráneas que aceptan `NULL`.
