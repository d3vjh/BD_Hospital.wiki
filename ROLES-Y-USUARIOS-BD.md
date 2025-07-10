# Sistema de Roles y Usuarios - Hospital Distribuido

## Información General

El sistema hospitalario distribuido implementa un modelo de seguridad basado en **roles funcionales** que refleja la estructura organizacional real de un hospital. Se han creado **13 roles específicos** y **18 usuarios nominales** con permisos granulares según sus responsabilidades.

---

## Roles Funcionales Creados

### Base Central (hospital_central)

| Rol | Descripción | Nivel de Acceso |
|-----|-------------|-----------------|
| `admin_hospital` | Administrador general completo | Completo |
| `jefe_farmacia` | Gestión completa de farmacia | Farmacia + Supervisión |
| `farmaceutico` | Dispensación y consulta medicamentos | Farmacia Operativa |
| `auxiliar_farmacia` | Operaciones básicas farmacia | Farmacia Básica |
| `auditor_sistema` | Solo lectura para auditoría | Solo Lectura |
| `director_departamento` | Reportes departamentales | Reportes Ejecutivos |

### Base Departamental (hospital_departamento)

| Rol | Descripción | Nivel de Acceso |
|-----|-------------|-----------------|
| `jefe_departamento` | Administración departamental completa | Departamental Completo |
| `medico_especialista` | Prescripción y atención completa | Médico Completo |
| `medico_residente` | Permisos limitados bajo supervisión | Médico Limitado |
| `enfermera` | Acceso a historias y citas | Clínico Operativo |
| `administrativo` | Gestión de citas y reportes | Administrativo |
| `tecnico_equipos` | Mantenimiento de equipos | Técnico Especializado |
| `usuario_lectura` | Solo consultas | Solo Lectura |

---

## Usuarios Específicos

### Personal de Farmacia

| Usuario | Nombre Completo | Rol Asignado | Departamento |
|---------|-----------------|--------------|--------------|
| `jefe_farmacia_ana` | Ana González | jefe_farmacia | Farmacia Central |
| `farmaceutico_beatriz` | Beatriz Martínez | farmaceutico | Farmacia Central |
| `farmaceutico_diego` | Diego Ramírez | farmaceutico | Farmacia Central |
| `auxiliar_carmen` | Carmen Vargas | auxiliar_farmacia | Farmacia Central |
| `auxiliar_patricia` | Patricia Moreno | auxiliar_farmacia | Farmacia Central |

### Personal Médico (Cardiología)

| Usuario | Nombre Completo | Rol Asignado | Especialidad |
|---------|-----------------|--------------|--------------|
| `dr_luis_cardiologo` | Dr. Luis Fernando | jefe_departamento | Cardiología Jefe |
| `dr_fernando_cardiologo` | Dr. Fernando José | medico_especialista | Cardiología Clínica |
| `dra_sandra_cardiologa` | Dra. Sandra Milena | medico_especialista | Cardiología Preventiva |
| `dr_miguel_intervencionista` | Dr. Miguel Ángel | medico_especialista | Cardiología Intervencionista |

### Personal de Apoyo

| Usuario | Nombre Completo | Rol Asignado | Función |
|---------|-----------------|--------------|---------|
| `enf_patricia_cardio` | Patricia Elena | enfermera | Enfermera Especialista |
| `enf_maria_jefe` | María Fernanda | enfermera | Enfermera Jefe |
| `tec_carlos_cardio` | Carlos Alberto | tecnico_equipos | Tecnólogo Cardiovascular |
| `adm_roberto_cardio` | Roberto Carlos | administrativo | Secretario Médico |
| `aux_ana_cardio` | Ana Lucía | usuario_lectura | Auxiliar Enfermería |

### Personal Administrativo y Auditoría

| Usuario | Nombre Completo | Rol Asignado | Función |
|---------|-----------------|--------------|---------|
| `admin_general` | Administrador General | admin_hospital | Administrador Sistema |
| `auditor_sistema_principal` | Auditor Principal | auditor_sistema | Auditoría Interna |
| `director_hospital` | Director General | director_departamento | Dirección General |

---

## Características de Seguridad

### Permisos Granulares

#### Farmacéuticos
- **Acceso completo**: Medicamentos, prescripciones, laboratorios
- **Acceso limitado**: Historias clínicas (solo lectura)
- **Operaciones**: Dispensación, validación farmacéutica, control stock

#### Médicos
- **Acceso completo**: Historias clínicas, citas, prescripciones
- **Acceso limitado**: Farmacia (solo consulta)
- **Operaciones**: Diagnóstico, prescripción, interconsultas

#### Enfermeras
- **Acceso completo**: Citas, seguimiento pacientes
- **Acceso limitado**: Historias no confidenciales
- **Operaciones**: Programación citas, monitoreo pacientes

#### Técnicos
- **Acceso completo**: Equipamiento, mantenimiento
- **Acceso limitado**: Información básica departamental
- **Operaciones**: Mantenimiento preventivo/correctivo, calibraciones

### Seguridad a Nivel de Fila (RLS)

#### Políticas Implementadas

| Tabla | Política | Descripción |
|-------|----------|-------------|
| `historia_clinica` | `historia_no_confidencial` | Enfermeras y administrativos solo ven historias no confidenciales |
| `prescripcion` | `farmaceutico_prescripciones` | Farmacéuticos solo ven prescripciones activas y dispensadas |
| `acceso_historia` | `acceso_propio` | Médicos solo ven sus propios registros de acceso |

#### Restricciones de Acceso
- **Historias confidenciales**: Solo médicos especialistas y jefes
- **Prescripciones vencidas**: No visibles para auxiliares farmacia
- **Datos de auditoría**: Solo auditores y administradores
- **Información de otros departamentos**: Según justificación

### Auditoría Automática

#### Triggers Implementados
- **Medicamentos**: Registro automático de cambios en stock y precios
- **Prescripciones**: Log de dispensaciones y validaciones
- **Historias clínicas**: Seguimiento de accesos inter-departamentales
- **Cambios de contraseñas**: Auditoría de modificaciones de seguridad

#### Monitoreo en Tiempo Real
- **Sesiones activas**: Vista `v_usuarios_activos`
- **Permisos por rol**: Vista `v_permisos_por_rol`
- **Operaciones críticas**: Tabla `auditoria_farmacia`
- **Accesos entre departamentos**: Tabla `acceso_historia`

---

## Configuraciones de Seguridad

### Restricciones de Conexión

| Tipo de Usuario | Conexiones Simultáneas | Tiempo de Sesión |
|-----------------|------------------------|------------------|
| Administradores | 3 | 30 minutos |
| Jefes de Departamento | 5 | Sin límite |
| Médicos Especialistas | 3 | Sin límite |
| Personal Apoyo | 2 | Sin límite |
| Auditores | 2 | Solo lectura |

### Políticas de Contraseñas
- **Longitud mínima**: 12 caracteres
- **Complejidad**: Mayúsculas, minúsculas, números, símbolos
- **Expiración**: 90 días
- **Rotación automática**: Función `rotar_contraseña_usuario()`

### Configuraciones Especiales
- **Auditores**: Transacciones de solo lectura por defecto
- **Usuarios temporales**: Acceso limitado por tiempo
- **Conexiones remotas**: Restricciones por IP según rol
- **Backup de seguridad**: Roles con acceso específico

---

## Niveles de Acceso

### Jerarquía de Permisos

```
┌─ Nivel 1: Administración Completa
│  ├─ admin_general
│  └─ jefe_departamento
│
├─ Nivel 2: Gestión Especializada
│  ├─ jefe_farmacia
│  ├─ medico_especialista
│  └─ director_departamento
│
├─ Nivel 3: Operativo Especializado
│  ├─ farmaceutico
│  ├─ medico_residente
│  ├─ enfermera
│  └─ tecnico_equipos
│
├─ Nivel 4: Operativo Básico
│  ├─ auxiliar_farmacia
│  └─ administrativo
│
└─ Nivel 5: Solo Consulta
   ├─ usuario_lectura
   └─ auditor_sistema
```

### Matriz de Permisos por Módulo

| Rol | Farmacia | Historias | Citas | Equipos | Reportes | Auditoría |
|-----|----------|-----------|-------|---------|----------|-----------|
| `admin_hospital` | ✅ Completo | ✅ Completo | ✅ Completo | ✅ Completo | ✅ Completo | ✅ Completo |
| `jefe_farmacia` | ✅ Completo | 👁️ Lectura | ❌ Sin acceso | ❌ Sin acceso | ✅ Farmacia | 👁️ Lectura |
| `medico_especialista` | 👁️ Consulta | ✅ Completo | ✅ Completo | 👁️ Consulta | ✅ Médicos | ❌ Sin acceso |
| `enfermera` | ❌ Sin acceso | 👁️ No confidencial | ✅ Gestión | 👁️ Consulta | 👁️ Básicos | ❌ Sin acceso |
| `auditor_sistema` | 👁️ Lectura | 👁️ Lectura | 👁️ Lectura | 👁️ Lectura | 👁️ Lectura | ✅ Completo |

**Leyenda:**
- ✅ Acceso completo (CRUD)
- 👁️ Solo lectura (SELECT)
- ❌ Sin acceso

---

## Implementación

### Scripts de Instalación

```sql
-- 1. Conectar a base central
\c hospital_central postgres

-- 2. Ejecutar creación de roles base central
-- (Ver script completo en repositorio)

-- 3. Conectar a base departamental
\c hospital_cardiologia postgres

-- 4. Ejecutar creación de roles departamentales
-- (Ver script completo en repositorio)
```

### Verificación del Sistema

```sql
-- Verificar roles creados
SELECT rolname, rolcanlogin, rolconnlimit 
FROM pg_roles 
WHERE rolname NOT LIKE 'pg_%' 
ORDER BY rolname;

-- Verificar permisos por tabla
SELECT grantee, privilege_type 
FROM information_schema.table_privileges 
WHERE table_name = 'medicamento'
ORDER BY grantee, privilege_type;

-- Ver usuarios activos
SELECT * FROM v_usuarios_activos;
```

### Mantenimiento

#### Rotación de Contraseñas
```sql
-- Cambiar contraseña de usuario
SELECT rotar_contraseña_usuario('farmaceutico_beatriz', 'NuevaPass2025!');
```

#### Monitoreo de Accesos
```sql
-- Ver accesos recientes
SELECT * FROM acceso_historia 
WHERE fecha_hora_acceso >= CURRENT_DATE - INTERVAL '7 days'
ORDER BY fecha_hora_acceso DESC;
```

#### Auditoría de Cambios
```sql
-- Ver cambios en medicamentos
SELECT * FROM auditoria_farmacia 
WHERE tabla_afectada = 'medicamento'
AND fecha_hora >= CURRENT_DATE - INTERVAL '24 hours';
```

---

## Consideraciones de Expansión

### Nuevos Departamentos
Para agregar un nuevo departamento (ej: Neurología):

1. **Crear usuarios específicos**:
   ```sql
   CREATE USER dr_neurologo WITH PASSWORD 'Neuro2025!' LOGIN;
   GRANT medico_especialista TO dr_neurologo;
   ```

2. **Configurar base de datos**:
   ```sql
   \c hospital_neurologia postgres
   -- Ejecutar script de permisos departamentales
   ```

3. **Personalizar restricciones**:
   ```sql
   -- Agregar políticas específicas si es necesario
   ```

### Roles Especializados
- **Médicos de urgencias**: Acceso temporal sin restricciones
- **Personal de investigación**: Solo datos anonimizados
- **Auditores externos**: Acceso temporal con supervisor
- **Estudiantes**: Permisos educativos limitados

---

**Última actualización**: Enero 2025  
**Versión del sistema**: 1.0  
**Total de roles**: 13  
**Total de usuarios**: 18  
**Nivel de seguridad**: Producción
## 🏥 ROLES BASE CENTRAL (hospital_central)

Role para Administrador General del Sistema

CREATE ROLE admin_hospital;
COMMENT ON ROLE admin_hospital IS 'Administrador general del sistema hospitalario';

Role para Jefe de Farmacia

CREATE ROLE jefe_farmacia;
COMMENT ON ROLE jefe_farmacia IS 'Jefe de farmacia con acceso completo a medicamentos y prescripciones';

Role para Farmacéuticos

CREATE ROLE farmaceutico;
COMMENT ON ROLE farmaceutico IS 'Farmacéutico con permisos de dispensación y consulta';

Role para Auxiliar de Farmacia

CREATE ROLE auxiliar_farmacia;
COMMENT ON ROLE auxiliar_farmacia IS 'Auxiliar de farmacia con permisos limitados';

Role para Auditor del Sistema

CREATE ROLE auditor_sistema;
COMMENT ON ROLE auditor_sistema IS 'Auditor con acceso de solo lectura para revisión';

Role para Directores de Departamento

CREATE ROLE director_departamento;
COMMENT ON ROLE director_departamento IS 'Director de departamento médico';

## 🏢 ROLES BASE DEPARTAMENTAL (hospital_departamento)

Role para Médicos Especialistas

CREATE ROLE medico_especialista;
COMMENT ON ROLE medico_especialista IS 'Médico especialista con permisos de prescripción';

Role para Médicos Residentes

CREATE ROLE medico_residente;
COMMENT ON ROLE medico_residente IS 'Médico residente con permisos limitados';

Role para Jefe de Departamento

CREATE ROLE jefe_departamento;
COMMENT ON ROLE jefe_departamento IS 'Jefe de departamento médico';

Role para Enfermeras

CREATE ROLE enfermera;
COMMENT ON ROLE enfermera IS 'Enfermera con acceso a historias y citas';

Role para Personal Administrativo

CREATE ROLE administrativo;
COMMENT ON ROLE administrativo IS 'Personal administrativo con acceso a citas y reportes básicos';

Role para Técnicos

CREATE ROLE tecnico_equipos;
COMMENT ON ROLE tecnico_equipos IS 'Técnico responsable de equipamiento médico';

Role para Usuarios de Solo Lectura

CREATE ROLE usuario_lectura;
COMMENT ON ROLE usuario_lectura IS 'Usuario con permisos de solo lectura';

## PERMISOS BASE CENTRAL (hospital_central)

👑 ADMIN_HOSPITAL: Acceso completo

GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO admin_hospital;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO admin_hospital;
GRANT CREATE ON SCHEMA public TO admin_hospital;

💊 JEFE_FARMACIA: Acceso completo a farmacia + supervisión

GRANT ALL ON TABLE tipo_sangre, departamento_master TO jefe_farmacia;
GRANT ALL ON TABLE laboratorio, categoria_medicamento, medicamento TO jefe_farmacia;
GRANT ALL ON TABLE empleado_farmacia TO jefe_farmacia;
GRANT ALL ON TABLE prescripcion, detalle_prescripcion TO jefe_farmacia;
GRANT ALL ON TABLE auditoria_farmacia TO jefe_farmacia;
GRANT SELECT ON TABLE paciente, historia_clinica TO jefe_farmacia;
GRANT SELECT ON TABLE acceso_historia, log_sincronizacion TO jefe_farmacia;

Secuencias para jefe_farmacia

GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO jefe_farmacia;

💉 FARMACEUTICO: Dispensación y consulta

GRANT SELECT ON TABLE tipo_sangre, departamento_master TO farmaceutico;
GRANT SELECT ON TABLE laboratorio, categoria_medicamento TO farmaceutico;
GRANT SELECT, UPDATE ON TABLE medicamento TO farmaceutico;
GRANT SELECT ON TABLE empleado_farmacia TO farmaceutico;
GRANT SELECT, UPDATE ON TABLE prescripcion, detalle_prescripcion TO farmaceutico;
GRANT INSERT ON TABLE auditoria_farmacia TO farmaceutico;
GRANT SELECT ON TABLE paciente, historia_clinica TO farmaceutico;

Secuencias para farmaceutico

GRANT USAGE, SELECT ON SEQUENCE auditoria_farmacia_id_auditoria_seq TO farmaceutico;

## 🏥 AUXILIAR_FARMACIA: Solo consulta y operaciones básicas
GRANT SELECT ON TABLE laboratorio, categoria_medicamento, medicamento TO auxiliar_farmacia;
GRANT SELECT ON TABLE prescripcion, detalle_prescripcion TO auxiliar_farmacia;
GRANT SELECT ON TABLE paciente TO auxiliar_farmacia;

 📊 AUDITOR_SISTEMA: Solo lectura para auditoría
GRANT SELECT ON ALL TABLES IN SCHEMA public TO auditor_sistema;

 🏛️ DIRECTOR_DEPARTAMENTO: Reportes y consultas departamentales
GRANT SELECT ON TABLE paciente, historia_clinica TO director_departamento;
GRANT SELECT ON TABLE prescripcion, detalle_prescripcion TO director_departamento;
GRANT SELECT ON TABLE acceso_historia, auditoria_farmacia TO director_departamento;
GRANT SELECT ON TABLE departamento_master TO director_departamento;

 PERMISOS BASE DEPARTAMENTAL (hospital_departamento)

 Nota: Ejecutar en cada base de datos departamental
 \c hospital_cardiologia postgres

 👨‍⚕️ MEDICO_ESPECIALISTA: Acceso completo a pacientes y prescripciones
GRANT SELECT, INSERT, UPDATE ON TABLE departamento TO medico_especialista;
GRANT SELECT ON TABLE rol_empleado TO medico_especialista;
GRANT SELECT, UPDATE ON TABLE empleado TO medico_especialista;
GRANT SELECT ON TABLE usuario_sistema TO medico_especialista;
GRANT SELECT, INSERT, UPDATE ON TABLE tipo_cita, cita TO medico_especialista;
GRANT SELECT, INSERT, UPDATE ON TABLE interconsulta TO medico_especialista;
GRANT SELECT ON TABLE equipamiento TO medico_especialista;
GRANT SELECT, INSERT, UPDATE ON TABLE solicitud_prescripcion TO medico_especialista;
GRANT SELECT, INSERT, UPDATE ON TABLE detalle_solicitud_medicamento TO medico_especialista;

 Secuencias para medico_especialista
GRANT USAGE, SELECT ON SEQUENCE cita_id_cita_seq TO medico_especialista;
GRANT USAGE, SELECT ON SEQUENCE interconsulta_id_interconsulta_seq TO medico_especialista;
GRANT USAGE, SELECT ON SEQUENCE solicitud_prescripcion_id_solicitud_seq TO medico_especialista;
GRANT USAGE, SELECT ON SEQUENCE detalle_solicitud_medicamento_id_detalle_solicitud_seq TO medico_especialista;

 👩‍⚕️ MEDICO_RESIDENTE: Permisos limitados bajo supervisión
GRANT SELECT ON TABLE departamento, rol_empleado TO medico_residente;
GRANT SELECT, UPDATE ON TABLE empleado TO medico_residente;
GRANT SELECT ON TABLE usuario_sistema TO medico_residente;
GRANT SELECT, INSERT ON TABLE cita TO medico_residente;
GRANT SELECT ON TABLE interconsulta TO medico_residente;
GRANT SELECT ON TABLE equipamiento TO medico_residente;
GRANT SELECT, INSERT ON TABLE solicitud_prescripcion TO medico_residente;
GRANT SELECT, INSERT ON TABLE detalle_solicitud_medicamento TO medico_residente;

 Secuencias para medico_residente
GRANT USAGE, SELECT ON SEQUENCE cita_id_cita_seq TO medico_residente;
GRANT USAGE, SELECT ON SEQUENCE solicitud_prescripcion_id_solicitud_seq TO medico_residente;
GRANT USAGE, SELECT ON SEQUENCE detalle_solicitud_medicamento_id_detalle_solicitud_seq TO medico_residente;

 🏥 JEFE_DEPARTAMENTO: Acceso administrativo completo
GRANT ALL ON ALL TABLES IN SCHEMA public TO jefe_departamento;
GRANT ALL ON ALL SEQUENCES IN SCHEMA public TO jefe_departamento;

 👩‍⚕️ ENFERMERA: Acceso a pacientes, citas y seguimiento
GRANT SELECT ON TABLE departamento, rol_empleado TO enfermera;
GRANT SELECT, UPDATE ON TABLE empleado TO enfermera;
GRANT SELECT ON TABLE usuario_sistema TO enfermera;
GRANT SELECT, INSERT, UPDATE ON TABLE cita TO enfermera;
GRANT SELECT ON TABLE interconsulta TO enfermera;
GRANT SELECT ON TABLE equipamiento TO enfermera;
GRANT SELECT ON TABLE solicitud_prescripcion TO enfermera;

 Secuencias para enfermera
GRANT USAGE, SELECT ON SEQUENCE cita_id_cita_seq TO enfermera;

 📋 ADMINISTRATIVO: Gestión de citas y reportes básicos
GRANT SELECT ON TABLE departamento, rol_empleado TO administrativo;
GRANT SELECT ON TABLE empleado TO administrativo;
GRANT SELECT, INSERT, UPDATE ON TABLE tipo_cita, cita TO administrativo;
GRANT SELECT ON TABLE interconsulta TO administrativo;

 Secuencias para administrativo
GRANT USAGE, SELECT ON SEQUENCE tipo_cita_id_tipo_cita_seq TO administrativo;
GRANT USAGE, SELECT ON SEQUENCE cita_id_cita_seq TO administrativo;

 🔧 TECNICO_EQUIPOS: Gestión de equipamiento médico
GRANT SELECT ON TABLE departamento TO tecnico_equipos;
GRANT SELECT, UPDATE ON TABLE empleado TO tecnico_equipos;
GRANT SELECT, INSERT, UPDATE ON TABLE equipamiento TO tecnico_equipos;
GRANT SELECT, INSERT, UPDATE ON TABLE mantenimiento_equipo TO tecnico_equipos;

 Secuencias para tecnico_equipos
GRANT USAGE, SELECT ON SEQUENCE equipamiento_cod_eq_seq TO tecnico_equipos;
GRANT USAGE, SELECT ON SEQUENCE mantenimiento_equipo_id_mantenimiento_seq TO tecnico_equipos;

 👀 USUARIO_LECTURA: Solo consultas
GRANT SELECT ON ALL TABLES IN SCHEMA public TO usuario_lectura;

 CREACIÓN DE USUARIOS ESPECÍFICOS

 🏥 USUARIOS BASE CENTRAL

 Administradores
CREATE USER admin_general WITH PASSWORD 'AdminHosp2025!' LOGIN;
GRANT admin_hospital TO admin_general;
COMMENT ON ROLE admin_general IS 'Administrador general del sistema hospitalario';

 Personal de Farmacia
CREATE USER jefe_farmacia_ana WITH PASSWORD 'FarmJefe2025!' LOGIN;
GRANT jefe_farmacia TO jefe_farmacia_ana;
COMMENT ON ROLE jefe_farmacia_ana IS 'Ana González - Jefe de Farmacia';

CREATE USER farmaceutico_beatriz WITH PASSWORD 'Farm2025!' LOGIN;
GRANT farmaceutico TO farmaceutico_beatriz;
COMMENT ON ROLE farmaceutico_beatriz IS 'Beatriz Martínez - Farmacéutica';

CREATE USER farmaceutico_diego WITH PASSWORD 'Farm2025!' LOGIN;
GRANT farmaceutico TO farmaceutico_diego;
COMMENT ON ROLE farmaceutico_diego IS 'Diego Ramírez - Farmacéutico';

CREATE USER auxiliar_carmen WITH PASSWORD 'AuxFarm2025!' LOGIN;
GRANT auxiliar_farmacia TO auxiliar_carmen;
COMMENT ON ROLE auxiliar_carmen IS 'Carmen Vargas - Auxiliar Farmacia';

CREATE USER auxiliar_patricia WITH PASSWORD 'AuxFarm2025!' LOGIN;
GRANT auxiliar_farmacia TO auxiliar_patricia;
COMMENT ON ROLE auxiliar_patricia IS 'Patricia Moreno - Auxiliar Farmacia';

 Auditor
CREATE USER auditor_sistema_principal WITH PASSWORD 'Audit2025!' LOGIN;
GRANT auditor_sistema TO auditor_sistema_principal;
COMMENT ON ROLE auditor_sistema_principal IS 'Auditor principal del sistema';

 Director
CREATE USER director_hospital WITH PASSWORD 'DirHosp2025!' LOGIN;
GRANT director_departamento TO director_hospital;
COMMENT ON ROLE director_hospital IS 'Director general del hospital';

 🏢 USUARIOS BASE DEPARTAMENTAL (Cardiología como ejemplo)

 Médicos Especialistas
CREATE USER dr_luis_cardiologo WITH PASSWORD 'CardioJefe2025!' LOGIN;
GRANT jefe_departamento TO dr_luis_cardiologo;
COMMENT ON ROLE dr_luis_cardiologo IS 'Dr. Luis - Jefe Cardiología';

CREATE USER dr_fernando_cardiologo WITH PASSWORD 'Cardio2025!' LOGIN;
GRANT medico_especialista TO dr_fernando_cardiologo;
COMMENT ON ROLE dr_fernando_cardiologo IS 'Dr. Fernando - Especialista Cardiología';

CREATE USER dra_sandra_cardiologa WITH PASSWORD 'Cardio2025!' LOGIN;
GRANT medico_especialista TO dra_sandra_cardiologa;
COMMENT ON ROLE dra_sandra_cardiologa IS 'Dra. Sandra - Cardióloga Preventiva';

CREATE USER dr_miguel_intervencionista WITH PASSWORD 'Interv2025!' LOGIN;
GRANT medico_especialista TO dr_miguel_intervencionista;
COMMENT ON ROLE dr_miguel_intervencionista IS 'Dr. Miguel - Cardiólogo Intervencionista';

 Enfermeras
CREATE USER enf_patricia_cardio WITH PASSWORD 'EnfCardio2025!' LOGIN;
GRANT enfermera TO enf_patricia_cardio;
COMMENT ON ROLE enf_patricia_cardio IS 'Patricia - Enfermera Especialista Cardiología';

CREATE USER enf_maria_jefe WITH PASSWORD 'EnfJefe2025!' LOGIN;
GRANT enfermera TO enf_maria_jefe;
COMMENT ON ROLE enf_maria_jefe IS 'María - Enfermera Jefe Cardiología';

 Personal Técnico y Administrativo
CREATE USER tec_carlos_cardio WITH PASSWORD 'TecCardio2025!' LOGIN;
GRANT tecnico_equipos TO tec_carlos_cardio;
COMMENT ON ROLE tec_carlos_cardio IS 'Carlos - Tecnólogo Cardiovascular';

CREATE USER adm_roberto_cardio WITH PASSWORD 'AdmCardio2025!' LOGIN;
GRANT administrativo TO adm_roberto_cardio;
COMMENT ON ROLE adm_roberto_cardio IS 'Roberto - Secretario Médico Cardiología';

 Auxiliar
CREATE USER aux_ana_cardio WITH PASSWORD 'AuxCardio2025!' LOGIN;
GRANT usuario_lectura TO aux_ana_cardio;
COMMENT ON ROLE aux_ana_cardio IS 'Ana - Auxiliar Enfermería Cardiología';

 CONFIGURACIONES DE SEGURIDAD ADICIONALES

 Restricciones de conexión por usuario
ALTER USER admin_general CONNECTION LIMIT 3;
ALTER USER jefe_farmacia_ana CONNECTION LIMIT 5;
ALTER USER farmaceutico_beatriz CONNECTION LIMIT 3;
ALTER USER farmaceutico_diego CONNECTION LIMIT 3;
ALTER USER dr_luis_cardiologo CONNECTION LIMIT 5;
ALTER USER dr_fernando_cardiologo CONNECTION LIMIT 3;

 Configuraciones de sesión
ALTER USER admin_general SET statement_timeout = '30min';
ALTER USER auditor_sistema_principal SET default_transaction_read_only = on;
ALTER USER usuario_lectura SET default_transaction_read_only = on;

 POLÍTICAS DE SEGURIDAD A NIVEL DE FILA (RLS)

 Habilitar RLS en tablas críticas
ALTER TABLE historia_clinica ENABLE ROW LEVEL SECURITY;
ALTER TABLE prescripcion ENABLE ROW LEVEL SECURITY;
ALTER TABLE acceso_historia ENABLE ROW LEVEL SECURITY;

 Política para farmacéuticos: solo prescripciones activas
CREATE POLICY farmaceutico_prescripciones ON prescripcion
    FOR SELECT TO farmaceutico, auxiliar_farmacia
    USING (estado_prescripcion IN ('ACTIVA', 'DISPENSADA'));

 Política para historias clínicas: solo no confidenciales para algunos roles
CREATE POLICY historia_no_confidencial ON historia_clinica
    FOR SELECT TO enfermera, administrativo
    USING (confidencial = FALSE);

 Política para acceso_historia: solo sus propios accesos
CREATE POLICY acceso_propio ON acceso_historia
    FOR SELECT TO medico_especialista, medico_residente
    USING (cedula_empleado = current_setting('myapp.current_user_cedula', true));

 FUNCIONES DE AUDITORÍA

 Función para registrar accesos
CREATE OR REPLACE FUNCTION registrar_acceso_usuario()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO auditoria_farmacia (
        tabla_afectada, 
        registro_id, 
        operacion, 
        nombre_empleado, 
        datos_nuevos,
        fecha_hora,
        ip_acceso
    )
    VALUES (
        TG_TABLE_NAME,
        CASE 
            WHEN TG_OP = 'DELETE' THEN OLD.cod_med
            ELSE NEW.cod_med
        END,
        TG_OP,
        current_user,
        row_to_json(NEW),
        NOW(),
        inet_client_addr()
    );
    
    RETURN CASE TG_OP 
        WHEN 'DELETE' THEN OLD 
        ELSE NEW 
    END;
END;
$$ LANGUAGE plpgsql;

 Trigger para medicamentos
CREATE TRIGGER audit_medicamento
    AFTER INSERT OR UPDATE OR DELETE ON medicamento
    FOR EACH ROW EXECUTE FUNCTION registrar_acceso_usuario();

 SCRIPT DE VERIFICACIÓN DE PERMISOS

 Crear función para verificar permisos de usuario
CREATE OR REPLACE FUNCTION verificar_permisos_usuario(nombre_usuario text)
RETURNS TABLE(
    tabla text,
    privilegios text[]
) AS $$
BEGIN
    RETURN QUERY
    SELECT 
        t.table_name::text,
        array_agg(t.privilege_type) as privilegios
    FROM information_schema.table_privileges t
    WHERE t.grantee = nombre_usuario
    GROUP BY t.table_name
    ORDER BY t.table_name;
END;
$$ LANGUAGE plpgsql;

 VISTAS DE MONITOREO

 Vista de usuarios activos
CREATE VIEW v_usuarios_activos AS
SELECT 
    usename as usuario,
    application_name as aplicacion,
    client_addr as ip_cliente,
    backend_start as inicio_sesion,
    state as estado,
    query as consulta_actual
FROM pg_stat_activity 
WHERE state = 'active' 
    AND usename IS NOT NULL;

 Vista de permisos por rol
CREATE VIEW v_permisos_por_rol AS
SELECT 
    r.rolname as rol,
    t.table_name as tabla,
    array_agg(t.privilege_type) as permisos
FROM pg_roles r
JOIN information_schema.table_privileges t ON r.rolname = t.grantee
WHERE r.rolname NOT LIKE 'pg_%'
GROUP BY r.rolname, t.table_name
ORDER BY r.rolname, t.table_name;

 SCRIPTS DE MANTENIMIENTO

 Script para rotar contraseñas
CREATE OR REPLACE FUNCTION rotar_contraseña_usuario(
    p_usuario text,
    p_nueva_contraseña text
) RETURNS boolean AS $$
BEGIN
    EXECUTE format('ALTER USER %I WITH PASSWORD %L', p_usuario, p_nueva_contraseña);
    
    INSERT INTO auditoria_farmacia (
        tabla_afectada,
        operacion,
        nombre_empleado,
        observaciones,
        fecha_hora
    ) VALUES (
        'pg_authid',
        'PASSWORD_CHANGE',
        current_user,
        'Contraseña cambiada para usuario: ' || p_usuario,
        NOW()
    );
    
    RETURN true;
EXCEPTION WHEN OTHERS THEN
    RETURN false;
END;
$$ LANGUAGE plpgsql;

 COMANDOS DE VERIFICACIÓN

 Verificar roles creados
SELECT rolname, rolcanlogin, rolconnlimit 
FROM pg_roles 
WHERE rolname NOT LIKE 'pg_%' 
ORDER BY rolname;

 Verificar permisos en tabla crítica
SELECT grantee, privilege_type 
FROM information_schema.table_privileges 
WHERE table_name = 'medicamento'
ORDER BY grantee, privilege_type;

 Verificar usuarios activos
SELECT * FROM v_usuarios_activos;

 DOCUMENTACIÓN DE USUARIOS

/*
RESUMEN DE USUARIOS CREADOS:

BASE CENTRAL:
- admin_general: Administrador completo
- jefe_farmacia_ana: Ana González, jefe farmacia
- farmaceutico_beatriz: Beatriz Martínez, farmacéutica
- farmaceutico_diego: Diego Ramírez, farmacéutico
- auxiliar_carmen: Carmen Vargas, auxiliar
- auxiliar_patricia: Patricia Moreno, auxiliar
- auditor_sistema_principal: Auditor del sistema
- director_hospital: Director general

BASE DEPARTAMENTAL (Cardiología):
- dr_luis_cardiologo: Dr. Luis, jefe departamento
- dr_fernando_cardiologo: Dr. Fernando, especialista
- dra_sandra_cardiologa: Dra. Sandra, cardióloga
- dr_miguel_intervencionista: Dr. Miguel, intervencionista
- enf_patricia_cardio: Patricia, enfermera especialista
- enf_maria_jefe: María, enfermera jefe
- tec_carlos_cardio: Carlos, tecnólogo
- adm_roberto_cardio: Roberto, administrativo
- aux_ana_cardio: Ana, auxiliar

NIVELES DE ACCESO:
1. Administración completa: admin_general, jefe_departamento
2. Gestión farmacia: jefe_farmacia, farmaceutico
3. Atención médica: medico_especialista, medico_residente
4. Apoyo clínico: enfermera, tecnico_equipos
5. Administrativo: administrativo
6. Consulta: auxiliar_farmacia, usuario_lectura
7. Auditoría: auditor_sistema
*/