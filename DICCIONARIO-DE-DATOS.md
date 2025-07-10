<html>
<body>
<!--StartFragment--><h1 class="text-2xl font-bold mt-1 text-text-100" level="1">📚 DICCIONARIO DE DATOS</h1>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Sistema Hospitalario Distribuido</h2>
<hr>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">📋 INFORMACIÓN GENERAL</h2>
<pre class="font-styrene border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Atributo | Valor
-- | --
Proyecto | Sistema Hospitalario Distribuido
SGBD | PostgreSQL 12+
Arquitectura | Distribuida (Central + Departamental)
Total Tablas | 24 tablas
Bases de Datos | hospital_central + hospital_departamento
Versión | 1.0
Fecha | Enero 2025

</pre>
<hr>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">🔍 ÍNDICES RECOMENDADOS</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3"><strong>Índices de Rendimiento</strong></h3>
<pre><div class="relative group/copy rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none text-text-300
          border-transparent
          transition
          font-ui
          tracking-tight
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)]
          hover:bg-bg-300
          aria-pressed:bg-bg-400
          aria-checked:bg-bg-400
          aria-expanded:bg-bg-400
          hover:text-text-100
          aria-pressed:text-text-100
          aria-checked:text-text-100
          aria-expanded:text-text-100 h-8 w-8 rounded-md active:scale-95 backdrop-blur-md" type="button" aria-label="Copiar al portapapeles" data-state="closed"><div class="relative"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="transition-all opacity-100 scale-100"><path d="M200,32H163.74a47.92,47.92,0,0,0-71.48,0H56A16,16,0,0,0,40,48V216a16,16,0,0,0,16,16H200a16,16,0,0,0,16-16V48A16,16,0,0,0,200,32Zm-72,0a32,32,0,0,1,32,32H96A32,32,0,0,1,128,32Zm72,184H56V48H82.75A47.93,47.93,0,0,0,80,64v8a8,8,0,0,0,8,8h80a8,8,0,0,0,8-8V64a47.93,47.93,0,0,0-2.75-16H200Z"></path></svg><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="absolute top-0 left-0 transition-all opacity-0 scale-50"><path d="M229.66,77.66l-128,128a8,8,0,0,1-11.32,0l-56-56a8,8,0,0,1,11.32-11.32L96,188.69,218.34,66.34a8,8,0,0,1,11.32,11.32Z"></path></svg></div></button></div></div><div class="text-text-500 text-xs p-3.5 pb-0">sql</div><div class=""><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-sql" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;">-- Base Central</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(198, 120, 221);">CREATE</span><span> </span><span class="token" style="color: rgb(198, 120, 221);">INDEX</span><span> idx_paciente_cedula </span><span class="token" style="color: rgb(198, 120, 221);">ON</span><span> paciente</span><span class="token" style="color: rgb(171, 178, 191);">(</span><span>cedula</span><span class="token" style="color: rgb(171, 178, 191);">)</span><span class="token" style="color: rgb(171, 178, 191);">;</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(198, 120, 221);">CREATE</span><span> </span><span class="token" style="color: rgb(198, 120, 221);">INDEX</span><span> idx_historia_paciente </span><span class="token" style="color: rgb(198, 120, 221);">ON</span><span> historia_clinica</span><span class="token" style="color: rgb(171, 178, 191);">(</span><span>cod_pac</span><span class="token" style="color: rgb(171, 178, 191);">)</span><span class="token" style="color: rgb(171, 178, 191);">;</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(198, 120, 221);">CREATE</span><span> </span><span class="token" style="color: rgb(198, 120, 221);">INDEX</span><span> idx_prescripcion_historia </span><span class="token" style="color: rgb(198, 120, 221);">ON</span><span> prescripcion</span><span class="token" style="color: rgb(171, 178, 191);">(</span><span>cod_hist</span><span class="token" style="color: rgb(171, 178, 191);">)</span><span class="token" style="color: rgb(171, 178, 191);">;</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(198, 120, 221);">CREATE</span><span> </span><span class="token" style="color: rgb(198, 120, 221);">INDEX</span><span> idx_medicamento_stock </span><span class="token" style="color: rgb(198, 120, 221);">ON</span><span> medicamento</span><span class="token" style="color: rgb(171, 178, 191);">(</span><span>stock_actual</span><span class="token" style="color: rgb(171, 178, 191);">)</span><span> </span><span class="token" style="color: rgb(198, 120, 221);">WHERE</span><span> stock_actual </span><span class="token" style="color: rgb(97, 175, 239);">&lt;=</span><span> stock_minimo</span><span class="token" style="color: rgb(171, 178, 191);">;</span><span>
</span></span><span>
</span><span><span></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;">-- Base Departamental  </span><span>
</span></span><span><span></span><span class="token" style="color: rgb(198, 120, 221);">CREATE</span><span> </span><span class="token" style="color: rgb(198, 120, 221);">INDEX</span><span> idx_cita_fecha </span><span class="token" style="color: rgb(198, 120, 221);">ON</span><span> cita</span><span class="token" style="color: rgb(171, 178, 191);">(</span><span>fecha_cita</span><span class="token" style="color: rgb(171, 178, 191);">)</span><span class="token" style="color: rgb(171, 178, 191);">;</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(198, 120, 221);">CREATE</span><span> </span><span class="token" style="color: rgb(198, 120, 221);">INDEX</span><span> idx_cita_empleado </span><span class="token" style="color: rgb(198, 120, 221);">ON</span><span> cita</span><span class="token" style="color: rgb(171, 178, 191);">(</span><span>id_emp</span><span class="token" style="color: rgb(171, 178, 191);">)</span><span class="token" style="color: rgb(171, 178, 191);">;</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(198, 120, 221);">CREATE</span><span> </span><span class="token" style="color: rgb(198, 120, 221);">INDEX</span><span> idx_empleado_departamento </span><span class="token" style="color: rgb(198, 120, 221);">ON</span><span> empleado</span><span class="token" style="color: rgb(171, 178, 191);">(</span><span>id_dept</span><span class="token" style="color: rgb(171, 178, 191);">)</span><span class="token" style="color: rgb(171, 178, 191);">;</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(198, 120, 221);">CREATE</span><span> </span><span class="token" style="color: rgb(198, 120, 221);">INDEX</span><span> idx_sesion_usuario </span><span class="token" style="color: rgb(198, 120, 221);">ON</span><span> sesion_usuario</span><span class="token" style="color: rgb(171, 178, 191);">(</span><span>id_usuario</span><span class="token" style="color: rgb(171, 178, 191);">)</span><span> </span><span class="token" style="color: rgb(198, 120, 221);">WHERE</span><span> estado_sesion </span><span class="token" style="color: rgb(97, 175, 239);">=</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">'ACTIVA'</span><span class="token" style="color: rgb(171, 178, 191);">;</span></span></code></pre></div></div></pre>
<hr>
<p class="whitespace-normal break-words"><strong>Versión del Diccionario</strong>: 1.0<br>
<strong>Fecha de Generación</strong>: Enero 2025<br>
<strong>Total de Objetos Documentados</strong>: 24 tablas, 10 enums, ~270 campos<br>
<strong>Sistema</strong>: PostgreSQL 12+</p><!--EndFragment-->
</body>
</html>