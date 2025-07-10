# Diccionario de Datos - Sistema Hospitalario Distribuido

## Información General

| Atributo | Valor |
|----------|-------|
| **Proyecto** | Sistema Hospitalario Distribuido |
| **SGBD** | PostgreSQL 12+ |
| **Arquitectura** | Distribuida (Central + Departamental) |
| **Total Tablas** | 24 tablas |
| **Bases de Datos** | hospital_central + hospital_departamento |
| **Versión** | 1.0 |
| **Fecha** | Enero 2025 |

---

## BASE DE DATOS CENTRAL (hospital_central)

### Tabla: tipo_sangre
**Descripción**: Catálogo maestro de tipos sanguíneos para clasificación de pacientes

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_tipo_sangre | SERIAL | - | NO | AUTO | PK | Identificador único del tipo de sangre |
| tipo_sangre | VARCHAR | 5 | NO | - | UK | Tipo sanguíneo (A+, B-, O+, AB-, etc.) |
| descripcion | VARCHAR | 100 | SÍ | - | - | Descripción detallada del tipo |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Fecha de creación del registro |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Fecha de última modificación |

**Constraints:**
- **PK**: id_tipo_sangre
- **UK**: tipo_sangre

---

### Tabla: departamento_master
**Descripción**: Control maestro de departamentos médicos del hospital (sin farmacia)

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_dept | SERIAL | - | NO | AUTO | PK | Identificador único del departamento |
| nom_dept | VARCHAR | 100 | NO | - | UK | Nombre del departamento médico |
| tipo_especialidad | VARCHAR | 100 | SÍ | - | - | Especialidad médica principal |
| ubicacion | VARCHAR | 200 | SÍ | - | - | Ubicación física en el hospital |
| telefono_dept | VARCHAR | 20 | SÍ | - | - | Teléfono del departamento |
| email_dept | VARCHAR | 100 | SÍ | - | CK | Email del departamento (formato válido) |
| database_name | VARCHAR | 50 | SÍ | - | UK | Nombre de la BD departamental |
| servidor_host | VARCHAR | 100 | SÍ | localhost | - | Host del servidor de BD |
| servidor_puerto | INTEGER | - | SÍ | 5432 | - | Puerto del servidor de BD |
| estado_departamento | VARCHAR | 20 | SÍ | ACTIVO | - | Estado operativo del departamento |
| fecha_creacion | DATE | - | SÍ | CURRENT_DATE | - | Fecha de creación del departamento |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: id_dept
- **UK**: nom_dept, database_name
- **CK**: email_dept (formato email válido)

---

### Tabla: paciente
**Descripción**: Registro maestro único de pacientes del hospital

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| cod_pac | SERIAL | - | NO | AUTO | PK | Código único del paciente |
| nom_pac | VARCHAR | 50 | NO | - | - | Nombre del paciente |
| apellido_pac | VARCHAR | 50 | NO | - | - | Apellido del paciente |
| dir_pac | VARCHAR | 200 | SÍ | - | - | Dirección de residencia |
| tel_pac | VARCHAR | 20 | SÍ | - | - | Teléfono de contacto |
| email_pac | VARCHAR | 100 | SÍ | - | CK | Email del paciente |
| fecha_nac | DATE | - | NO | - | CK | Fecha de nacimiento |
| genero | genero_enum | - | SÍ | - | - | Género (M, F, OTRO) |
| cedula | VARCHAR | 20 | NO | - | UK | Número de cédula |
| num_seguro | VARCHAR | 50 | SÍ | - | - | Número de seguro médico |
| id_tipo_sangre | INTEGER | - | SÍ | - | FK | Referencia a tipo_sangre |
| estado_paciente | estado_paciente_enum | - | SÍ | ACTIVO | - | Estado del paciente |
| departamentos_atencion | JSON | - | SÍ | [] | - | Lista de departamentos que lo atienden |
| id_dept_principal | INTEGER | - | SÍ | - | FK | Departamento principal de atención |
| fecha_ultima_atencion | DATE | - | SÍ | - | - | Última fecha de atención médica |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: cod_pac
- **UK**: cedula
- **FK**: id_tipo_sangre → tipo_sangre(id_tipo_sangre)
- **FK**: id_dept_principal → departamento_master(id_dept)
- **CK**: email_pac (formato válido), fecha_nac <= CURRENT_DATE

---

### Tabla: historia_clinica
**Descripción**: Expedientes médicos centralizados con acceso controlado entre departamentos

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| cod_hist | SERIAL | - | NO | AUTO | PK | Código único de historia clínica |
| cod_pac | INTEGER | - | NO | - | FK,UK | Referencia única al paciente |
| fecha_creacion | DATE | - | SÍ | CURRENT_DATE | - | Fecha de creación de la historia |
| observaciones_generales | TEXT | - | SÍ | - | - | Observaciones médicas generales |
| peso_kg | DECIMAL | 5,2 | SÍ | - | CK | Peso del paciente en kilogramos |
| altura_cm | DECIMAL | 5,2 | SÍ | - | CK | Altura del paciente en centímetros |
| alergias_conocidas | TEXT | - | SÍ | - | - | Alergias médicas conocidas |
| antecedentes_familiares | TEXT | - | SÍ | - | - | Antecedentes médicos familiares |
| antecedentes_personales | TEXT | - | SÍ | - | - | Antecedentes médicos personales |
| id_dept_origen | INTEGER | - | NO | - | FK | Departamento que creó la historia |
| departamentos_acceso | JSON | - | SÍ | [] | - | Lista de departamentos con acceso |
| confidencial | BOOLEAN | - | SÍ | FALSE | - | Marca de confidencialidad |
| estado_historia | estado_historia_enum | - | SÍ | ACTIVA | - | Estado de la historia |
| fecha_ultima_modificacion | TIMESTAMP | - | SÍ | CURRENT_TIMESTAMP | - | Última modificación |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: cod_hist
- **UK**: cod_pac
- **FK**: cod_pac → paciente(cod_pac)
- **FK**: id_dept_origen → departamento_master(id_dept)
- **CK**: peso_kg > 0 AND peso_kg <= 500, altura_cm > 0 AND altura_cm <= 300

---

### Tabla: laboratorio
**Descripción**: Catálogo de laboratorios farmacéuticos proveedores de medicamentos

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_laboratorio | SERIAL | - | NO | AUTO | PK | Identificador único del laboratorio |
| nombre_laboratorio | VARCHAR | 100 | NO | - | UK | Nombre del laboratorio farmacéutico |
| telefono_lab | VARCHAR | 20 | SÍ | - | - | Teléfono de contacto |
| email_lab | VARCHAR | 100 | SÍ | - | CK | Email del laboratorio |
| direccion_lab | VARCHAR | 200 | SÍ | - | - | Dirección física del laboratorio |
| pais_origen | VARCHAR | 50 | SÍ | - | - | País de origen del laboratorio |
| contacto_comercial | VARCHAR | 100 | SÍ | - | - | Nombre del contacto comercial |
| telefono_comercial | VARCHAR | 20 | SÍ | - | - | Teléfono del contacto comercial |
| condiciones_pago | VARCHAR | 100 | SÍ | - | - | Condiciones de pago acordadas |
| tiempo_entrega_dias | INTEGER | - | SÍ | 7 | - | Tiempo promedio de entrega |
| certificacion_iso | BOOLEAN | - | SÍ | FALSE | - | Tiene certificación ISO |
| certificacion_fda | BOOLEAN | - | SÍ | FALSE | - | Tiene certificación FDA |
| certificacion_invima | BOOLEAN | - | SÍ | FALSE | - | Tiene certificación INVIMA |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: id_laboratorio
- **UK**: nombre_laboratorio
- **CK**: email_lab (formato email válido)

---

### Tabla: categoria_medicamento
**Descripción**: Clasificación farmacológica de medicamentos por grupos terapéuticos

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_categoria | SERIAL | - | NO | AUTO | PK | Identificador único de categoría |
| nombre_categoria | VARCHAR | 50 | NO | - | UK | Nombre de la categoría farmacológica |
| descripcion_categoria | TEXT | - | SÍ | - | - | Descripción detallada de la categoría |
| codigo_atc | VARCHAR | 10 | SÍ | - | - | Código ATC (Anatomical Therapeutic Chemical) |
| grupo_terapeutico | VARCHAR | 100 | SÍ | - | - | Grupo terapéutico principal |
| requiere_receta | BOOLEAN | - | SÍ | TRUE | - | Requiere prescripción médica |
| medicamento_controlado | BOOLEAN | - | SÍ | FALSE | - | Es medicamento controlado |
| nivel_control | INTEGER | - | SÍ | 0 | CK | Nivel de control (0-4) |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: id_categoria
- **UK**: nombre_categoria
- **CK**: nivel_control BETWEEN 0 AND 4

---

### Tabla: medicamento
**Descripción**: Inventario centralizado de medicamentos de la farmacia hospitalaria

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| cod_med | SERIAL | - | NO | AUTO | PK | Código único del medicamento |
| nom_med | VARCHAR | 100 | NO | - | - | Nombre comercial del medicamento |
| principio_activo | VARCHAR | 200 | NO | - | - | Principio activo del medicamento |
| descripcion_med | TEXT | - | SÍ | - | - | Descripción detallada del medicamento |
| concentracion | VARCHAR | 50 | SÍ | - | - | Concentración del principio activo |
| forma_farmaceutica | VARCHAR | 50 | SÍ | - | - | Forma farmacéutica (tableta, ampolla, etc.) |
| stock_actual | INTEGER | - | SÍ | 0 | CK | Cantidad actual en inventario |
| stock_minimo | INTEGER | - | SÍ | 10 | CK | Stock mínimo de reorden |
| stock_maximo | INTEGER | - | SÍ | 1000 | CK | Stock máximo permitido |
| precio_unitario | DECIMAL | 10,2 | SÍ | 0.00 | CK | Precio de venta por unidad |
| precio_compra | DECIMAL | 10,2 | SÍ | - | - | Precio de compra por unidad |
| margen_ganancia | DECIMAL | 5,2 | SÍ | 20.00 | - | Porcentaje de margen de ganancia |
| lote | VARCHAR | 50 | SÍ | - | - | Número de lote del medicamento |
| fecha_vencimiento | DATE | - | SÍ | - | CK | Fecha de vencimiento del lote |
| fecha_fabricacion | DATE | - | SÍ | - | - | Fecha de fabricación del lote |
| id_laboratorio | INTEGER | - | SÍ | - | FK | Referencia al laboratorio fabricante |
| id_categoria | INTEGER | - | SÍ | - | FK | Referencia a la categoría farmacológica |
| estado_medicamento | estado_medicamento_enum | - | SÍ | DISPONIBLE | - | Estado del medicamento |
| temperatura_almacenamiento | VARCHAR | 50 | SÍ | AMBIENTE | - | Condiciones de temperatura |
| condiciones_especiales | TEXT | - | SÍ | - | - | Condiciones especiales de almacenamiento |
| registro_sanitario | VARCHAR | 50 | SÍ | - | - | Número de registro sanitario |
| codigo_barras | VARCHAR | 50 | SÍ | - | UK | Código de barras único |
| codigo_cum | VARCHAR | 20 | SÍ | - | UK | Código CUM (Código Único de Medicamento) |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: cod_med
- **UK**: codigo_barras, codigo_cum
- **FK**: id_laboratorio → laboratorio(id_laboratorio)
- **FK**: id_categoria → categoria_medicamento(id_categoria)
- **CK**: stock_actual >= 0, stock_minimo >= 0, stock_maximo >= stock_minimo
- **CK**: precio_unitario >= 0
- **CK**: fecha_vencimiento > fecha_fabricacion (si ambas no son NULL)

---

### Tabla: prescripcion
**Descripción**: Prescripciones médicas centralizadas de todos los departamentos

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| cod_prescripcion | SERIAL | - | NO | AUTO | PK | Código único de prescripción |
| cod_hist | INTEGER | - | NO | - | FK | Referencia a historia clínica |
| id_emp_prescriptor | INTEGER | - | NO | - | - | ID del empleado prescriptor (BD departamental) |
| id_dept_prescriptor | INTEGER | - | NO | - | FK | Departamento que prescribe |
| nombre_prescriptor | VARCHAR | 100 | NO | - | - | Nombre del médico prescriptor |
| cedula_prescriptor | VARCHAR | 20 | NO | - | - | Cédula del médico prescriptor |
| fecha_prescripcion | DATE | - | SÍ | CURRENT_DATE | - | Fecha de la prescripción |
| observaciones_prescripcion | TEXT | - | SÍ | - | - | Observaciones médicas |
| diagnostico_asociado | VARCHAR | 200 | SÍ | - | - | Diagnóstico relacionado |
| estado_prescripcion | estado_prescripcion_enum | - | SÍ | ACTIVA | - | Estado de la prescripción |
| fecha_dispensacion | DATE | - | SÍ | - | - | Fecha de dispensación en farmacia |
| id_farmaceutico_dispensador | INTEGER | - | SÍ | - | - | ID del farmacéutico dispensador |
| nombre_dispensador | VARCHAR | 100 | SÍ | - | - | Nombre del farmacéutico |
| validada_farmaceutico | BOOLEAN | - | SÍ | FALSE | - | Validación farmacéutica |
| id_farmaceutico_validador | INTEGER | - | SÍ | - | - | ID del farmacéutico validador |
| nombre_validador | VARCHAR | 100 | SÍ | - | - | Nombre del validador |
| observaciones_farmaceuticas | TEXT | - | SÍ | - | - | Observaciones del farmacéutico |
| fecha_validacion | TIMESTAMP | - | SÍ | - | - | Fecha y hora de validación |
| vigencia_dias | INTEGER | - | SÍ | 30 | CK | Vigencia en días de la prescripción |
| fecha_vencimiento | DATE | - | SÍ | - | CK | Fecha de vencimiento de la prescripción |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: cod_prescripcion
- **FK**: cod_hist → historia_clinica(cod_hist)
- **FK**: id_dept_prescriptor → departamento_master(id_dept)
- **CK**: vigencia_dias > 0
- **CK**: fecha_vencimiento >= fecha_prescripcion (si no es NULL)

---

### Tabla: detalle_prescripcion
**Descripción**: Medicamentos específicos incluidos en cada prescripción médica

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_detalle | SERIAL | - | NO | AUTO | PK | Identificador único del detalle |
| cod_prescripcion | INTEGER | - | NO | - | FK | Referencia a la prescripción |
| cod_med | INTEGER | - | NO | - | FK | Referencia al medicamento |
| dosis | VARCHAR | 100 | NO | - | - | Dosis del medicamento |
| frecuencia | VARCHAR | 100 | NO | - | - | Frecuencia de administración |
| duracion_dias | INTEGER | - | NO | - | CK | Duración del tratamiento en días |
| instrucciones_especiales | TEXT | - | SÍ | - | - | Instrucciones especiales de uso |
| cantidad_total | INTEGER | - | NO | - | CK | Cantidad total prescrita |
| cantidad_dispensada | INTEGER | - | SÍ | 0 | CK | Cantidad ya dispensada |
| cantidad_pendiente | INTEGER | - | SÍ | - | - | Cantidad pendiente por dispensar |
| via_administracion | VARCHAR | 50 | SÍ | - | - | Vía de administración del medicamento |
| momento_administracion | VARCHAR | 100 | SÍ | - | - | Momento de administración |
| efectos_secundarios | TEXT | - | SÍ | - | - | Efectos secundarios conocidos |
| contraindicaciones | TEXT | - | SÍ | - | - | Contraindicaciones del medicamento |
| interacciones_medicamentosas | TEXT | - | SÍ | - | - | Interacciones con otros medicamentos |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: id_detalle
- **FK**: cod_prescripcion → prescripcion(cod_prescripcion)
- **FK**: cod_med → medicamento(cod_med)
- **CK**: cantidad_total > 0, duracion_dias > 0
- **CK**: cantidad_dispensada >= 0 AND cantidad_dispensada <= cantidad_total

---

### Tabla: empleado_farmacia
**Descripción**: Personal especializado de la farmacia hospitalaria centralizada

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_emp_farmacia | SERIAL | - | NO | AUTO | PK | Identificador único del empleado |
| nom_emp | VARCHAR | 50 | NO | - | - | Nombre del empleado |
| apellido_emp | VARCHAR | 50 | NO | - | - | Apellido del empleado |
| cedula | VARCHAR | 20 | NO | - | UK | Número de cédula del empleado |
| email_emp | VARCHAR | 100 | SÍ | - | CK | Email del empleado |
| telefono_emp | VARCHAR | 20 | SÍ | - | - | Teléfono del empleado |
| fecha_contratacion | DATE | - | SÍ | CURRENT_DATE | - | Fecha de contratación |
| fecha_nacimiento | DATE | - | NO | - | CK | Fecha de nacimiento |
| cargo | VARCHAR | 50 | NO | - | - | Cargo en farmacia |
| numero_licencia | VARCHAR | 50 | SÍ | - | - | Número de licencia profesional |
| certificaciones | JSON | - | SÍ | [] | - | Lista de certificaciones |
| turno_preferido | VARCHAR | 20 | SÍ | DIURNO | - | Turno preferido de trabajo |
| ultimo_acceso | TIMESTAMP | - | SÍ | - | - | Último acceso al sistema |
| intentos_acceso_fallidos | INTEGER | - | SÍ | 0 | - | Intentos fallidos de acceso |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: id_emp
- **UK**: cedula
- **FK**: id_dept → departamento(id_dept)
- **FK**: id_rol → rol_empleado(id_rol)
- **CK**: email_emp (formato email válido)
- **CK**: fecha_nacimiento <= CURRENT_DATE - INTERVAL '18 years'
- **CK**: fecha_contratacion <= CURRENT_DATE
- **CK**: ano_graduacion BETWEEN 1950 AND EXTRACT(YEAR FROM CURRENT_DATE)

---

### Tabla: usuario_sistema
**Descripción**: Credenciales y configuración de acceso al sistema para empleados

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_usuario | SERIAL | - | NO | AUTO | PK | Identificador único del usuario |
| id_emp | INTEGER | - | NO | - | FK,UK | Referencia única al empleado |
| username | VARCHAR | 50 | NO | - | UK | Nombre de usuario |
| password_hash | VARCHAR | 255 | NO | - | - | Hash de la contraseña |
| salt | VARCHAR | 100 | NO | - | - | Salt para encriptación |
| fecha_creacion | TIMESTAMP | - | SÍ | CURRENT_TIMESTAMP | - | Fecha de creación del usuario |
| ultimo_acceso | TIMESTAMP | - | SÍ | - | - | Último acceso del usuario |
| intentos_fallidos | INTEGER | - | SÍ | 0 | CK | Intentos fallidos de login |
| cuenta_activa | BOOLEAN | - | SÍ | TRUE | - | Estado de la cuenta |
| token_recuperacion | VARCHAR | 255 | SÍ | - | - | Token para recuperación |
| token_expiracion | TIMESTAMP | - | SÍ | - | - | Expiración del token |
| configuracion_usuario | JSON | - | SÍ | {} | - | Configuración personalizada |
| preferencias_interfaz | JSON | - | SÍ | {} | - | Preferencias de interfaz |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: id_usuario
- **UK**: id_emp, username
- **FK**: id_emp → empleado(id_emp)
- **CK**: LENGTH(username) >= 4
- **CK**: intentos_fallidos >= 0 AND intentos_fallidos <= 10

---

### Tabla: sesion_usuario
**Descripción**: Control de sesiones activas y auditoría de accesos al sistema

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_sesion | SERIAL | - | NO | AUTO | PK | Identificador único de sesión |
| id_usuario | INTEGER | - | NO | - | FK | Referencia al usuario |
| fecha_inicio | TIMESTAMP | - | SÍ | CURRENT_TIMESTAMP | - | Fecha y hora de inicio |
| fecha_fin | TIMESTAMP | - | SÍ | - | CK | Fecha y hora de fin |
| ip_acceso | INET | - | SÍ | - | - | Dirección IP de acceso |
| user_agent | TEXT | - | SÍ | - | - | Agente de usuario (navegador) |
| estado_sesion | estado_sesion_enum | - | SÍ | ACTIVA | - | Estado de la sesión |
| ubicacion_geografica | VARCHAR | 100 | SÍ | - | - | Ubicación geográfica |
| dispositivo | VARCHAR | 100 | SÍ | - | - | Tipo de dispositivo |
| acciones_realizadas | INTEGER | - | SÍ | 0 | - | Número de acciones en la sesión |
| ultima_actividad | TIMESTAMP | - | SÍ | CURRENT_TIMESTAMP | - | Última actividad registrada |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |

**Constraints:**
- **PK**: id_sesion
- **FK**: id_usuario → usuario_sistema(id_usuario)
- **CK**: fecha_fin IS NULL OR fecha_fin >= fecha_inicio

---

### Tabla: tipo_cita
**Descripción**: Tipos de cita específicos del departamento médico

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_tipo_cita | SERIAL | - | NO | AUTO | PK | Identificador único del tipo |
| nombre_tipo | VARCHAR | 50 | NO | - | UK | Nombre del tipo de cita |
| duracion_default_min | INTEGER | - | SÍ | 30 | CK | Duración por defecto en minutos |
| costo_base | DECIMAL | 10,2 | SÍ | 0.00 | CK | Costo base de la cita |
| descripcion_tipo | TEXT | - | SÍ | - | - | Descripción del tipo de cita |
| requiere_preparacion | BOOLEAN | - | SÍ | FALSE | - | Requiere preparación especial |
| permite_urgencia | BOOLEAN | - | SÍ | TRUE | - | Permite atención urgente |
| requiere_interconsulta | BOOLEAN | - | SÍ | FALSE | - | Requiere interconsulta |
| configuracion_especial | JSON | - | SÍ | {} | - | Configuración específica |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: id_tipo_cita
- **UK**: nombre_tipo
- **CK**: duracion_default_min > 0
- **CK**: costo_base >= 0

---

### Tabla: cita
**Descripción**: Agenda de citas del departamento con referencia a pacientes centrales

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_cita | SERIAL | - | NO | AUTO | PK | Identificador único de la cita |
| cod_pac | INTEGER | - | NO | - | - | Código del paciente (BD central) |
| id_emp | INTEGER | - | NO | - | FK | Empleado que atiende |
| id_tipo_cita | INTEGER | - | NO | - | FK | Tipo de cita |
| id_dept | INTEGER | - | NO | - | FK | Departamento que atiende |
| fecha_cita | DATE | - | NO | - | CK | Fecha de la cita |
| hora_inicio | TIME | - | NO | - | - | Hora de inicio |
| hora_fin | TIME | - | SÍ | - | CK | Hora de finalización |
| duracion_real_min | INTEGER | - | SÍ | - | CK | Duración real en minutos |
| motivo_consulta | TEXT | - | SÍ | - | - | Motivo de la consulta |
| sintomas_principales | TEXT | - | SÍ | - | - | Síntomas principales |
| diagnostico_preliminar | TEXT | - | SÍ | - | - | Diagnóstico preliminar |
| diagnostico_final | TEXT | - | SÍ | - | - | Diagnóstico final |
| observaciones_cita | TEXT | - | SÍ | - | - | Observaciones de la cita |
| recomendaciones | TEXT | - | SÍ | - | - | Recomendaciones médicas |
| requiere_seguimiento | BOOLEAN | - | SÍ | FALSE | - | Requiere seguimiento |
| fecha_seguimiento | DATE | - | SÍ | - | - | Fecha de seguimiento |
| prioridad | VARCHAR | 20 | SÍ | NORMAL | - | Prioridad de la cita |
| estado_cita | estado_cita_enum | - | SÍ | PROGRAMADA | - | Estado de la cita |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: id_cita
- **FK**: id_emp → empleado(id_emp)
- **FK**: id_tipo_cita → tipo_cita(id_tipo_cita)
- **FK**: id_dept → departamento(id_dept)
- **CK**: fecha_cita >= CURRENT_DATE - INTERVAL '1 year'
- **CK**: duracion_real_min IS NULL OR duracion_real_min > 0
- **CK**: hora_fin IS NULL OR hora_fin >= hora_inicio

---

### Tabla: interconsulta
**Descripción**: Solicitudes de interconsulta entre departamentos médicos

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_interconsulta | SERIAL | - | NO | AUTO | PK | Identificador único de interconsulta |
| cod_pac | INTEGER | - | NO | - | - | Código del paciente (BD central) |
| id_cita_origen | INTEGER | - | SÍ | - | FK | Cita que originó la interconsulta |
| id_emp_solicitante | INTEGER | - | NO | - | FK | Empleado solicitante |
| id_dept_solicitante | INTEGER | - | NO | - | FK | Departamento solicitante |
| dept_destino_nombre | VARCHAR | 100 | NO | - | - | Nombre del departamento destino |
| id_dept_destino | INTEGER | - | SÍ | - | - | ID del departamento destino |
| motivo_interconsulta | TEXT | - | NO | - | - | Motivo de la interconsulta |
| hallazgos_relevantes | TEXT | - | SÍ | - | - | Hallazgos clínicos relevantes |
| pregunta_especifica | TEXT | - | SÍ | - | - | Pregunta específica al especialista |
| urgente | BOOLEAN | - | SÍ | FALSE | - | Es interconsulta urgente |
| fecha_solicitud | DATE | - | SÍ | CURRENT_DATE | - | Fecha de solicitud |
| fecha_respuesta_esperada | DATE | - | SÍ | - | - | Fecha esperada de respuesta |
| fecha_respuesta_recibida | DATE | - | SÍ | - | CK | Fecha de respuesta recibida |
| respuesta_interconsulta | TEXT | - | SÍ | - | - | Respuesta del especialista |
| id_emp_respondente | INTEGER | - | SÍ | - | - | Empleado que responde |
| nombre_respondente | VARCHAR | 100 | SÍ | - | - | Nombre del especialista |
| estado_interconsulta | VARCHAR | 20 | SÍ | PENDIENTE | - | Estado de la interconsulta |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: id_interconsulta
- **FK**: id_cita_origen → cita(id_cita)
- **FK**: id_emp_solicitante → empleado(id_emp)
- **FK**: id_dept_solicitante → departamento(id_dept)
- **CK**: fecha_respuesta_recibida IS NULL OR fecha_respuesta_recibida >= fecha_solicitud

---

### Tabla: equipamiento
**Descripción**: Equipos médicos específicos del departamento

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| cod_eq | SERIAL | - | NO | AUTO | PK | Código único del equipo |
| nom_eq | VARCHAR | 100 | NO | - | - | Nombre del equipo |
| modelo | VARCHAR | 50 | SÍ | - | - | Modelo del equipo |
| numero_serie | VARCHAR | 100 | SÍ | - | UK | Número de serie único |
| descripcion_eq | TEXT | - | SÍ | - | - | Descripción del equipo |
| id_dept | INTEGER | - | NO | - | FK | Departamento propietario |
| id_tipo_equipo | INTEGER | - | NO | - | - | Tipo de equipo (BD central) |
| id_proveedor | INTEGER | - | SÍ | - | - | Proveedor (BD central) |
| estado_equipo | estado_equipo_enum | - | SÍ | OPERATIVO | - | Estado operativo |
| ubicacion_especifica | VARCHAR | 100 | SÍ | - | - | Ubicación específica |
| responsable_equipo | INTEGER | - | SÍ | - | FK | Empleado responsable |
| fecha_adquisicion | DATE | - | SÍ | - | - | Fecha de adquisición |
| costo_adquisicion | DECIMAL | 12,2 | SÍ | - | CK | Costo de adquisición |
| garantia_meses | INTEGER | - | SÍ | - | - | Meses de garantía |
| fecha_fin_garantia | DATE | - | SÍ | - | CK | Fecha fin de garantía |
| proxima_calibracion | DATE | - | SÍ | - | - | Próxima calibración |
| frecuencia_calibracion_dias | INTEGER | - | SÍ | 365 | - | Frecuencia de calibración |
| ultimo_mantenimiento | DATE | - | SÍ | - | - | Último mantenimiento |
| observaciones_equipo | TEXT | - | SÍ | - | - | Observaciones del equipo |
| manual_usuario | VARCHAR | 200 | SÍ | - | - | Ruta del manual de usuario |
| configuracion_tecnica | JSON | - | SÍ | {} | - | Configuración técnica |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: cod_eq
- **UK**: numero_serie
- **FK**: id_dept → departamento(id_dept)
- **FK**: responsable_equipo → empleado(id_emp)
- **CK**: fecha_fin_garantia IS NULL OR fecha_fin_garantia >= fecha_adquisicion
- **CK**: costo_adquisicion IS NULL OR costo_adquisicion >= 0

---

### Tabla: mantenimiento_equipo
**Descripción**: Historial de mantenimientos preventivos y correctivos de equipos

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_mantenimiento | SERIAL | - | NO | AUTO | PK | Identificador único del mantenimiento |
| cod_eq | INTEGER | - | NO | - | FK | Equipo al que se realizó mantenimiento |
| fecha_mantenimiento | DATE | - | SÍ | CURRENT_DATE | - | Fecha del mantenimiento |
| tipo_mantenimiento | VARCHAR | 50 | NO | - | - | Tipo de mantenimiento |
| descripcion_trabajo | TEXT | - | NO | - | - | Descripción del trabajo realizado |
| costo_mantenimiento | DECIMAL | 10,2 | SÍ | 0.00 | CK | Costo del mantenimiento |
| tiempo_fuera_servicio_horas | INTEGER | - | SÍ | - | CK | Tiempo fuera de servicio |
| id_emp_responsable | INTEGER | - | SÍ | - | FK | Empleado responsable |
| empresa_externa | VARCHAR | 100 | SÍ | - | - | Empresa externa de mantenimiento |
| tecnico_externo | VARCHAR | 100 | SÍ | - | - | Técnico externo |
| telefono_tecnico | VARCHAR | 20 | SÍ | - | - | Teléfono del técnico |
| estado_posterior | VARCHAR | 20 | SÍ | OPERATIVO | - | Estado posterior al mantenimiento |
| observaciones_tecnicas | TEXT | - | SÍ | - | - | Observaciones técnicas |
| piezas_reemplazadas | TEXT | - | SÍ | - | - | Piezas reemplazadas |
| requiere_seguimiento | BOOLEAN | - | SÍ | FALSE | - | Requiere seguimiento |
| proxima_revision | DATE | - | SÍ | - | - | Próxima revisión |
| garantia_trabajo_dias | INTEGER | - | SÍ | 30 | - | Garantía del trabajo en días |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: id_mantenimiento
- **FK**: cod_eq → equipamiento(cod_eq)
- **FK**: id_emp_responsable → empleado(id_emp)
- **CK**: costo_mantenimiento >= 0
- **CK**: tiempo_fuera_servicio_horas IS NULL OR tiempo_fuera_servicio_horas >= 0

---

### Tabla: solicitud_prescripcion
**Descripción**: Solicitudes de prescripción enviadas a la farmacia central

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_solicitud | SERIAL | - | NO | AUTO | PK | Identificador único de solicitud |
| cod_pac | INTEGER | - | NO | - | - | Código del paciente (BD central) |
| cod_hist | INTEGER | - | NO | - | - | Código de historia clínica (BD central) |
| id_cita | INTEGER | - | SÍ | - | FK | Cita asociada |
| id_emp_prescriptor | INTEGER | - | NO | - | FK | Empleado prescriptor |
| diagnostico | VARCHAR | 200 | NO | - | - | Diagnóstico asociado |
| observaciones_medicas | TEXT | - | SÍ | - | - | Observaciones médicas |
| urgente | BOOLEAN | - | SÍ | FALSE | - | Es solicitud urgente |
| fecha_solicitud | TIMESTAMP | - | SÍ | CURRENT_TIMESTAMP | - | Fecha de solicitud |
| estado_solicitud | VARCHAR | 20 | SÍ | ENVIADA | - | Estado de la solicitud |
| id_prescripcion_central | INTEGER | - | SÍ | - | - | ID en BD central |
| fecha_respuesta_farmacia | TIMESTAMP | - | SÍ | - | - | Fecha de respuesta |
| observaciones_farmacia | TEXT | - | SÍ | - | - | Observaciones de farmacia |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: id_solicitud
- **FK**: id_cita → cita(id_cita)
- **FK**: id_emp_prescriptor → empleado(id_emp)

---

### Tabla: detalle_solicitud_medicamento
**Descripción**: Detalles de medicamentos solicitados en cada prescripción

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_detalle_solicitud | SERIAL | - | NO | AUTO | PK | Identificador único del detalle |
| id_solicitud | INTEGER | - | NO | - | FK | Solicitud de prescripción |
| nombre_medicamento | VARCHAR | 100 | NO | - | - | Nombre del medicamento |
| principio_activo | VARCHAR | 200 | SÍ | - | - | Principio activo |
| concentracion | VARCHAR | 50 | SÍ | - | - | Concentración |
| forma_farmaceutica | VARCHAR | 50 | SÍ | - | - | Forma farmacéutica |
| dosis | VARCHAR | 100 | NO | - | - | Dosis prescrita |
| frecuencia | VARCHAR | 100 | NO | - | - | Frecuencia de administración |
| duracion_dias | INTEGER | - | NO | - | CK | Duración en días |
| cantidad_solicitada | INTEGER | - | NO | - | CK | Cantidad solicitada |
| instrucciones_especiales | TEXT | - | SÍ | - | - | Instrucciones especiales |
| via_administracion | VARCHAR | 50 | SÍ | - | - | Vía de administración |
| justificacion_medica | TEXT | - | SÍ | - | - | Justificación médica |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |

**Constraints:**
- **PK**: id_detalle_solicitud
- **FK**: id_solicitud → solicitud_prescripcion(id_solicitud)
- **CK**: duracion_dias > 0
- **CK**: cantidad_solicitada > 0

---

## TIPOS DE DATOS ENUMERADOS

### Base Central (hospital_central)

| Enum | Valores | Descripción |
|------|---------|-------------|
| estado_paciente_enum | ACTIVO, INACTIVO, FALLECIDO, TRANSFERIDO | Estado del paciente |
| estado_historia_enum | ACTIVA, CERRADA, ARCHIVADA | Estado de la historia clínica |
| tipo_operacion_enum | LECTURA, ESCRITURA, MODIFICACION, ELIMINACION | Tipo de operación de auditoría |
| genero_enum | M, F, OTRO | Género del paciente |
| estado_medicamento_enum | DISPONIBLE, AGOTADO, VENCIDO, RETIRADO | Estado del medicamento |
| estado_prescripcion_enum | ACTIVA, DISPENSADA, CANCELADA, VENCIDA | Estado de la prescripción |

### Base Departamental (hospital_departamento)

| Enum | Valores | Descripción |
|------|---------|-------------|
| estado_empleado_enum | ACTIVO, INACTIVO, VACACIONES, LICENCIA | Estado del empleado |
| estado_cita_enum | PROGRAMADA, CONFIRMADA, EN_CURSO, COMPLETADA, CANCELADA, NO_ASISTIO | Estado de la cita |
| estado_equipo_enum | OPERATIVO, MANTENIMIENTO, FUERA_SERVICIO, REPARACION | Estado del equipo |
| estado_sesion_enum | ACTIVA, CERRADA, EXPIRADA | Estado de la sesión |

---

## RESUMEN DE RELACIONES

### Relaciones 1:1
- `paciente` ↔ `historia_clinica`
- `empleado` ↔ `usuario_sistema`

### Relaciones 1:N Principales
- `departamento_master` → `paciente` (1:N)
- `tipo_sangre` → `paciente` (1:N)
- `historia_clinica` → `prescripcion` (1:N)
- `prescripcion` → `detalle_prescripcion` (1:N)
- `medicamento` → `detalle_prescripcion` (1:N)
- `laboratorio` → `medicamento` (1:N)
- `categoria_medicamento` → `medicamento` (1:N)
- `departamento` → `empleado` (1:N)
- `rol_empleado` → `empleado` (1:N)
- `empleado` → `cita` (1:N)
- `tipo_cita` → `cita` (1:N)
- `equipamiento` → `mantenimiento_equipo` (1:N)

### Relaciones N:M
- `empleado` ↔ `historia_clinica` (a través de `acceso_historia`)
- `departamento` ↔ `paciente` (atención múltiple)

---

## ESTADÍSTICAS DEL MODELO

| Métrica | Base Central | Base Departamental | Total |
|---------|--------------|-------------------|-------|
| **Tablas** | 13 | 11 | 24 |
| **Campos** | ~150 | ~120 | ~270 |
| **Primary Keys** | 13 | 11 | 24 |
| **Foreign Keys** | 8 | 12 | 20 |
| **Unique Constraints** | 15 | 8 | 23 |
| **Check Constraints** | 25 | 18 | 43 |
| **Enums** | 6 | 4 | 10 |

---

## ÍNDICES RECOMENDADOS

### Índices de Rendimiento
```sql
-- Base Central
CREATE INDEX idx_paciente_cedula ON paciente(cedula);
CREATE INDEX idx_historia_paciente ON historia_clinica(cod_pac);
CREATE INDEX idx_prescripcion_historia ON prescripcion(cod_hist);
CREATE INDEX idx_medicamento_stock ON medicamento(stock_actual) WHERE stock_actual <= stock_minimo;

-- Base Departamental  
CREATE INDEX idx_cita_fecha ON cita(fecha_cita);
CREATE INDEX idx_cita_empleado ON cita(id_emp);
CREATE INDEX idx_empleado_departamento ON empleado(id_dept);
CREATE INDEX idx_sesion_usuario ON sesion_usuario(id_usuario) WHERE estado_sesion = 'ACTIVA';
```

---

**Versión del Diccionario**: 1.0  
**Fecha de Generación**: Enero 2025  
**Total de Objetos Documentados**: 24 tablas, 10 enums, ~270 campos  
**Sistema**: PostgreSQL 12+ - | SÍ | [] | - | Lista de certificaciones |
| estado_empleado | VARCHAR | 20 | SÍ | ACTIVO | - | Estado del empleado |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: id_emp_farmacia
- **UK**: cedula
- **CK**: email_emp (formato email válido)
- **CK**: fecha_nacimiento <= CURRENT_DATE - INTERVAL '18 years'

---

### Tabla: acceso_historia
**Descripción**: Auditoría de accesos inter-departamentales a historias clínicas

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_acceso | SERIAL | - | NO | AUTO | PK | Identificador único del acceso |
| cod_hist | INTEGER | - | NO | - | FK | Historia clínica accedida |
| id_emp_externo | INTEGER | - | NO | - | - | ID del empleado externo |
| id_dept_empleado | INTEGER | - | NO | - | FK | Departamento del empleado |
| nombre_empleado | VARCHAR | 100 | SÍ | - | - | Nombre del empleado |
| cedula_empleado | VARCHAR | 20 | SÍ | - | - | Cédula del empleado |
| fecha_hora_acceso | TIMESTAMP | - | SÍ | CURRENT_TIMESTAMP | - | Fecha y hora del acceso |
| tipo_operacion | tipo_operacion_enum | - | NO | - | - | Tipo de operación realizada |
| justificacion_acceso | TEXT | - | NO | - | CK | Justificación del acceso |
| ip_acceso | INET | - | SÍ | - | - | Dirección IP de acceso |
| ubicacion_geografica | VARCHAR | 100 | SÍ | - | - | Ubicación geográfica |
| acceso_autorizado | BOOLEAN | - | SÍ | TRUE | - | Si el acceso fue autorizado |
| id_autorizador | INTEGER | - | SÍ | - | - | ID de quien autorizó |
| fecha_autorizacion | TIMESTAMP | - | SÍ | - | - | Fecha de autorización |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |

**Constraints:**
- **PK**: id_acceso
- **FK**: cod_hist → historia_clinica(cod_hist)
- **FK**: id_dept_empleado → departamento_master(id_dept)
- **CK**: LENGTH(justificacion_acceso) >= 10

---

## BASE DE DATOS DEPARTAMENTAL (hospital_departamento)

### Tabla: departamento
**Descripción**: Configuración local del departamento médico

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_dept | SERIAL | - | NO | AUTO | PK | Identificador único del departamento |
| nom_dept | VARCHAR | 100 | NO | - | - | Nombre del departamento |
| ubicacion | VARCHAR | 200 | SÍ | - | - | Ubicación física del departamento |
| tipo_especialidad | VARCHAR | 100 | SÍ | - | - | Tipo de especialidad médica |
| telefono_dept | VARCHAR | 20 | SÍ | - | - | Teléfono del departamento |
| email_dept | VARCHAR | 100 | SÍ | - | CK | Email del departamento |
| horario_atencion | JSON | - | SÍ | {} | - | Horarios de atención por día |
| configuracion_especial | JSON | - | SÍ | {} | - | Configuraciones específicas |
| jefe_departamento | VARCHAR | 100 | SÍ | - | - | Nombre del jefe del departamento |
| capacidad_atencion | INTEGER | - | SÍ | 50 | - | Capacidad de atención diaria |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: id_dept
- **CK**: email_dept (formato email válido)

---

### Tabla: rol_empleado
**Descripción**: Roles específicos del departamento médico con permisos del sistema

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_rol | SERIAL | - | NO | AUTO | PK | Identificador único del rol |
| nombre_rol | VARCHAR | 50 | NO | - | UK | Nombre del rol |
| descripcion_rol | TEXT | - | SÍ | - | - | Descripción del rol |
| permisos_sistema | JSON | - | SÍ | {} | - | Permisos del sistema en JSON |
| nivel_acceso | INTEGER | - | SÍ | 1 | CK | Nivel de acceso (1-4) |
| puede_prescribir | BOOLEAN | - | SÍ | FALSE | - | Puede prescribir medicamentos |
| puede_ver_historias | BOOLEAN | - | SÍ | FALSE | - | Puede ver historias clínicas |
| puede_modificar_historias | BOOLEAN | - | SÍ | FALSE | - | Puede modificar historias |
| puede_agendar_citas | BOOLEAN | - | SÍ | FALSE | - | Puede agendar citas |
| puede_generar_reportes | BOOLEAN | - | SÍ | FALSE | - | Puede generar reportes |
| created_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de creación |
| updated_at | TIMESTAMP | - | NO | CURRENT_TIMESTAMP | - | Timestamp de modificación |

**Constraints:**
- **PK**: id_rol
- **UK**: nombre_rol
- **CK**: nivel_acceso BETWEEN 1 AND 4

---

### Tabla: empleado
**Descripción**: Personal médico y administrativo del departamento

| Campo | Tipo | Tamaño | NULL | Default | Constraint | Descripción |
|-------|------|--------|------|---------|------------|-------------|
| id_emp | SERIAL | - | NO | AUTO | PK | Identificador único del empleado |
| nom_emp | VARCHAR | 50 | NO | - | - | Nombre del empleado |
| apellido_emp | VARCHAR | 50 | NO | - | - | Apellido del empleado |
| dir_emp | VARCHAR | 200 | SÍ | - | - | Dirección del empleado |
| tel_emp | VARCHAR | 20 | SÍ | - | - | Teléfono del empleado |
| email_emp | VARCHAR | 100 | SÍ | - | CK | Email del empleado |
| fecha_contratacion | DATE | - | SÍ | CURRENT_DATE | CK | Fecha de contratación |
| fecha_nacimiento | DATE | - | NO | - | CK | Fecha de nacimiento |
| cedula | VARCHAR | 20 | NO | - | UK | Número de cédula |
| estado_empleado | estado_empleado_enum | - | SÍ | ACTIVO | - | Estado del empleado |
| id_dept | INTEGER | - | NO | - | FK | Referencia al departamento |
| id_rol | INTEGER | - | NO | - | FK | Referencia al rol |
| numero_licencia | VARCHAR | 50 | SÍ | - | - | Número de licencia profesional |
| especialidad_medica | VARCHAR | 100 | SÍ | - | - | Especialidad médica |
| universidad_titulo | VARCHAR | 150 | SÍ | - | - | Universidad donde obtuvo el título |
| ano_graduacion | INTEGER | - | SÍ | - | CK | Año de graduación |
| certificaciones | JSON |