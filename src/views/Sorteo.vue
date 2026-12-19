<template>
  <div class="container-fluid py-3">
    <h1 class="text-center mb-4 text-primary fw-bold">
      <i class="bi bi-shuffle me-2"></i>Sorteo Aleatorio de Casilleros y Mantenimiento
    </h1>

    <!-- PASO 1: EXCEPCIONES (RENOVACIÓN / ASIGNACIÓN DIRECTA / ALTO RENDIMIENTO) -->
    <div class="card shadow mb-4">
      <div class="card-header bg-dark text-white d-flex flex-column flex-md-row justify-content-between align-items-md-center gap-2">
        <h5 class="mb-0">1. Excepciones y Alto Rendimiento (Asignación directa — Exentos de mantenimiento)</h5>
        <div class="d-flex align-items-center gap-2">
          <span class="badge bg-warning text-dark">{{ excepcionesActivas.length }} activas</span>
          <button
            v-if="excepciones.length"
            type="button"
            class="btn btn-outline-danger btn-sm"
            :disabled="borrandoTodas"
            @click="eliminarTodasExcepciones"
          >
            <i class="bi bi-trash3-fill me-1"></i>
            {{ borrandoTodas ? 'Borrando...' : 'Borrar todas' }}
          </button>
        </div>
      </div>
      <div class="card-body">
        <div class="alert alert-info py-2 mb-3 small">
          <i class="bi bi-award-fill me-1"></i>
          Los alumnos de <strong>alto rendimiento (1 por grupo)</strong> y aquellos con <strong>asignación manual/directa</strong>
          quedan <strong>exentos</strong> de las actividades mensuales de limpieza y mantenimiento como recompensa por su desempeño y cumplimiento con la Academia de Mantenimiento Industrial.
        </div>

        <!-- Registro individual -->
        <form @submit.prevent="agregarExcepcion" class="row g-3 align-items-end mb-4">
          <div class="col-12 col-md-3">
            <label class="form-label fw-bold">Buscar alumno con casillero actual (opcional)</label>
            <select class="form-select" @change="seleccionarAlumnoActual($event)">
              <option value="">-- Elegir de casilleros actuales --</option>
              <option v-for="a in assignmentsActuales" :key="a.id" :value="a.matricula">
                #{{ a.numero_casillero }} - {{ a.alumno }} ({{ a.matricula }})
              </option>
            </select>
          </div>
          <div class="col-6 col-md-2">
            <label class="form-label fw-bold">Matrícula *</label>
            <input v-model="nuevaExcepcion.matricula" class="form-control" required placeholder="Ej. 240347" />
          </div>
          <div class="col-6 col-md-3">
            <label class="form-label fw-bold">Nombre Completo *</label>
            <input v-model="nuevaExcepcion.alumno" class="form-control" required placeholder="Nombre del alumno" />
          </div>
          <div class="col-8 col-md-2">
            <label class="form-label fw-bold">Motivo *</label>
            <select v-model="nuevaExcepcion.motivo" class="form-select" required>
              <option value="Alto Rendimiento Académico">Alto Rendimiento (1 por grupo)</option>
              <option value="Chico/Chica UTXJ">Chico/Chica UTXJ (1 año / 3 cuat.)</option>
              <option value="Mejor Aprovechamiento Académico">Mejor Aprovechamiento (1 cuat.)</option>
              <option value="Cumplimiento de Servicio">Cumplimiento de Servicio (1 cuat.)</option>
            </select>
          </div>
          <div class="col-4 col-md-1">
            <label class="form-label fw-bold">Casillero</label>
            <input
              v-model.number="nuevaExcepcion.numero_casillero_fijo"
              type="number"
              min="1"
              :max="config.total_casilleros"
              class="form-control"
              placeholder="Auto"
            />
          </div>
          <div class="col-12 col-md-1 d-grid">
            <button type="submit" class="btn btn-success">
              <i class="bi bi-plus-lg"></i>
            </button>
          </div>
        </form>

        <!-- CARGA MASIVA POR MATRÍCULA (ALTO RENDIMIENTO) -->
        <div class="border rounded p-3 mb-4 bg-light">
          <div class="d-flex flex-column flex-md-row justify-content-between align-items-md-center gap-2 mb-2">
            <h6 class="mb-0 fw-bold text-primary">
              <i class="bi bi-people-fill me-1"></i>Carga Masiva por Matrícula (Detección automática de Nombre y Grupo)
            </h6>
            <span v-if="!participantes.length" class="badge bg-warning text-dark">
              Tip: Carga primero el CSV en el Paso 2 para detectar todos los grupos
            </span>
          </div>

          <div class="row g-3 align-items-end">
            <div class="col-12 col-md-5">
              <label class="form-label small fw-bold mb-1">Matrículas (una por línea o separadas por coma)</label>
              <textarea
                v-model="textoExcepcionesMasivas"
                class="form-control form-control-sm"
                rows="3"
                placeholder="Pega aquí las matrículas, ej:&#10;260196&#10;260408&#10;260515"
              ></textarea>
            </div>

            <div class="col-12 col-md-3">
              <label class="form-label small fw-bold mb-1">Motivo para todos</label>
              <select v-model="motivoMasivo" class="form-select form-select-sm">
                <option value="Alto Rendimiento Académico">Alto Rendimiento (1 por grupo)</option>
                <option value="Mejor Aprovechamiento Académico">Mejor Aprovechamiento (1 cuat.)</option>
                <option value="Chico/Chica UTXJ">Chico/Chica UTXJ (1 año / 3 cuat.)</option>
                <option value="Cumplimiento de Servicio">Cumplimiento de Servicio (1 cuat.)</option>
              </select>
            </div>

            <div class="col-6 col-md-2">
              <div class="form-check mb-1">
                <input
                  id="chkCasilleroAuto"
                  v-model="asignarCasilleroSecuencial"
                  type="checkbox"
                  class="form-check-input"
                />
                <label for="chkCasilleroAuto" class="form-check-label small fw-bold">
                  Casillero fijo desde:
                </label>
              </div>
              <input
                v-model.number="casilleroInicioMasivo"
                type="number"
                min="1"
                :max="config.total_casilleros"
                class="form-control form-control-sm"
                :disabled="!asignarCasilleroSecuencial"
                placeholder="Ej. 1"
              />
            </div>

            <div class="col-6 col-md-2 d-grid">
              <button
                type="button"
                class="btn btn-primary btn-sm fw-bold"
                :disabled="!listosParaAgregarMasivo.length || guardandoMasivo"
                @click="agregarExcepcionesMasivas"
              >
                <i class="bi bi-cloud-upload me-1"></i>
                {{ guardandoMasivo ? 'Guardando...' : `Agregar (${listosParaAgregarMasivo.length})` }}
              </button>
            </div>
          </div>

          <!-- Vista previa de matrículas detectadas -->
          <div v-if="vistaPreviaMasiva.length" class="mt-3">
            <div class="d-flex flex-wrap gap-2 mb-2 small">
              <span class="badge bg-success">Detectados listos: {{ listosParaAgregarMasivo.length }}</span>
              <span v-if="yaRegistradosMasivo.length" class="badge bg-secondary">
                Ya registrados: {{ yaRegistradosMasivo.length }}
              </span>
              <span v-if="noEncontradosMasivo.length" class="badge bg-danger">
                No encontrados: {{ noEncontradosMasivo.length }}
              </span>
            </div>

            <div class="table-responsive" style="max-height: 220px; overflow-y: auto;">
              <table class="table table-sm table-bordered bg-white align-middle mb-0 small">
                <thead class="table-light sticky-top">
                  <tr>
                    <th>Matrícula</th>
                    <th>Alumno Detectado</th>
                    <th>Grado y Grupo</th>
                    <th>Carrera</th>
                    <th>Casillero</th>
                    <th>Estado</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="item in vistaPreviaMasiva" :key="item.matricula">
                    <td><code>{{ item.matricula }}</code></td>
                    <td><strong>{{ item.alumno || '—' }}</strong></td>
                    <td>{{ item.cuatrimestre ? `${item.cuatrimestre}° ${item.grupo}` : '—' }}</td>
                    <td>{{ item.carrera || '—' }}</td>
                    <td>{{ item.numero_casillero_fijo ? `#${item.numero_casillero_fijo}` : 'Auto' }}</td>
                    <td>
                      <span v-if="item.estado === 'listo'" class="badge bg-success">Listo</span>
                      <span v-else-if="item.estado === 'duplicado'" class="badge bg-secondary">Ya existe</span>
                      <span v-else class="badge bg-danger">No encontrado</span>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>

        <div class="table-responsive" v-if="excepciones.length">
          <table class="table table-sm table-hover align-middle mb-0">
            <thead class="table-light">
              <tr>
                <th>Matrícula</th>
                <th>Alumno</th>
                <th>Motivo</th>
                <th>Casillero Fijo</th>
                <th>Cuatrimestres Restantes</th>
                <th>Estado</th>
                <th>Acción</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="exc in excepciones" :key="exc.id">
                <td>{{ exc.matricula }}</td>
                <td><strong>{{ exc.alumno }}</strong></td>
                <td><span class="badge bg-info text-dark">{{ exc.motivo }}</span></td>
                <td>{{ exc.numero_casillero_fijo ? `#${exc.numero_casillero_fijo}` : 'Asignación directa' }}</td>
                <td>
                  <span class="badge bg-primary">{{ exc.cuatrimestres_restantes }}</span>
                </td>
                <td>
                  <span class="badge" :class="exc.activa ? 'bg-success' : 'bg-secondary'">
                    {{ exc.activa ? 'Activa' : 'Finalizada' }}
                  </span>
                </td>
                <td>
                  <button class="btn btn-outline-danger btn-sm" @click="eliminarExcepcion(exc.id)">
                    <i class="bi bi-trash"></i>
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <p v-else class="text-muted mb-0">No hay excepciones registradas todavía.</p>
      </div>
    </div>

    <!-- PASO 2: CARGAR CSV Y CONFIGURAR SORTEO -->
    <div class="card shadow mb-4">
      <div class="card-header bg-primary text-white d-flex flex-column flex-md-row justify-content-between align-items-center gap-2">
        <h5 class="mb-0">2. Cargar Listado CSV de Alumnos y Configurar Sorteo</h5>
        <button
          v-if="esVistaPrevia && assignmentsActuales.length"
          type="button"
          class="btn btn-light btn-sm fw-bold"
          @click="cargarListadoDesdeBD(true)"
        >
          <i class="bi bi-database-check me-1"></i>Volver al Listado Guardado en BD
        </button>
      </div>
      <div class="card-body">
        <div class="row g-3 align-items-end">
          <div class="col-12 col-md-3">
            <label class="form-label fw-bold">Archivo CSV del Área</label>
            <input type="file" accept=".csv" class="form-control" @change="subirCSV" />
            <small class="text-muted">Excluye 6° y 10° (Estadía) y sube +1 el grado.</small>
          </div>

          <div class="col-12 col-md-3">
            <label class="form-label fw-bold">Periodo Nuevo</label>
            <select v-model="config.periodo" class="form-select" @change="generarSorteoMantenimiento(false)">
              <option v-for="p in periodosDisponibles" :key="p" :value="p">{{ p }}</option>
            </select>
          </div>

          <div class="col-6 col-md-2">
            <label class="form-label fw-bold">Total Casilleros</label>
            <input v-model.number="config.total_casilleros" type="number" min="1" class="form-control" />
          </div>

          <div class="col-6 col-md-2">
            <label
              class="form-label fw-bold"
              title="Reservados para alumnos de Alto Rendimiento (1 por grupo) y asignaciones manuales"
            >
              Apartados Alto Rend.
            </label>
            <input
              v-model.number="config.lugares_apartados"
              type="number"
              min="0"
              :max="config.total_casilleros"
              class="form-control border-warning"
            />
            <small class="text-muted">Casilleros #1 al #{{ config.lugares_apartados }}</small>
          </div>

          <div class="col-12 col-md-2 d-grid">
            <button
              class="btn btn-warning fw-bold"
              :disabled="!participantes.length || cargando"
              @click="simularSorteo"
            >
              <i class="bi bi-dice-5 me-1"></i>
              {{ esVistaPrevia ? 'Re-Sortear' : 'Sortear' }}
            </button>
          </div>
        </div>

        <!-- Excluir alumnos dados de baja -->
        <div class="mt-3" v-if="participantes.length">
          <label class="form-label fw-bold text-danger">
            <i class="bi bi-person-x-fill me-1"></i>Excluir alumnos dados de baja (opcional)
          </label>
          <textarea
            v-model="textoBajas"
            class="form-control"
            rows="2"
            placeholder="Pega aquí las matrículas dadas de baja separadas por coma o salto de línea (ej: 250318, 260095)"
          ></textarea>
          <small class="text-muted">
            Se excluirán <strong>{{ matriculasBaja.length }}</strong> matrícula(s) antes de realizar el sorteo.
          </small>
        </div>

        <!-- Resumen de carga CSV -->
        <div v-if="resumenCSV" class="row g-3 mt-3 text-center">
          <div class="col-4">
            <div class="p-3 border rounded bg-light">
              <h4 class="mb-0 fw-bold text-primary">{{ resumenCSV.total_leidos }}</h4>
              <small class="text-muted">Alumnos en CSV</small>
            </div>
          </div>
          <div class="col-4">
            <div class="p-3 border rounded bg-light">
              <h4 class="mb-0 fw-bold text-success">{{ resumenCSV.total_elegibles }}</h4>
              <small class="text-muted">Elegibles (1° a 9°)</small>
            </div>
          </div>
          <div class="col-4">
            <div class="p-3 border rounded bg-light">
              <h4 class="mb-0 fw-bold text-danger">{{ resumenCSV.total_excluidos_decimo }}</h4>
              <small class="text-muted">Excluidos (6° y 10° Estadía)</small>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- PASO 3: RESULTADOS (DESDE BD O VISTA PREVIA), EXPORTACIÓN Y CONFIRMACIÓN -->
    <div v-if="resultadoSorteo" class="card shadow mb-4">
      <div
        class="card-header text-white d-flex flex-column flex-lg-row justify-content-between align-items-center gap-2"
        :class="esVistaPrevia ? 'bg-warning text-dark' : 'bg-success'"
      >
        <div class="d-flex align-items-center gap-2">
          <h5 class="mb-0">
            3. {{ esVistaPrevia ? 'Vista Previa del Nuevo Sorteo (Sin guardar)' : 'Listado Oficial Guardado en Base de Datos' }} — {{ config.periodo }}
          </h5>
        </div>

        <div class="d-flex flex-wrap gap-2">
          <button class="btn btn-dark btn-sm fw-bold" @click="exportarListadoPDF">
            <i class="bi bi-file-earmark-pdf-fill me-1"></i>PDF por Grupo (WhatsApp)
          </button>
          <button class="btn btn-light btn-sm fw-bold" @click="exportarResultadosCSV">
            <i class="bi bi-file-earmark-spreadsheet me-1"></i>Exportar CSV
          </button>
          <button
            v-if="esVistaPrevia"
            class="btn btn-danger btn-sm fw-bold"
            :disabled="aplicando"
            @click="abrirModalPassword"
          >
            <i class="bi bi-lock-fill me-1"></i>
            {{ aplicando ? 'Aplicando...' : 'Confirmar y Aplicar a Base de Datos' }}
          </button>
        </div>
      </div>

      <div class="card-body">
        <div v-if="esVistaPrevia" class="alert alert-warning py-2">
          <i class="bi bi-shield-lock-fill me-2"></i>
          Esta es una <strong>vista previa</strong>. Para aplicar estos cambios a la base de datos presiona
          <strong>Confirmar y Aplicar</strong> e ingresa la contraseña de administrador.
          Los <strong>{{ resultadoSorteo.resumen.apartados ?? config.lugares_apartados }} casilleros apartados</strong>
          quedarán libres (verdes) en el Dashboard para asignación manual de alumnos de alto rendimiento (exentos de mantenimiento).
        </div>

        <div v-else class="alert alert-success py-2">
          <i class="bi bi-database-check me-2"></i>
          Mostrando los <strong>{{ todosAsignados.length }} casilleros actualmente guardados en la base de datos</strong>.
          Puedes descargar el <strong>PDF por Grupo</strong> (incluye el calendario de mantenimiento) o el <strong>CSV</strong> en cualquier momento.
        </div>

        <!-- Tarjetas de resumen -->
        <div class="row g-3 text-center mb-4">
          <div class="col-6 col-md-3">
            <div class="card border-warning">
              <div class="card-body py-2">
                <h3 class="fw-bold text-warning mb-0">
                  {{ resultadoSorteo.resumen.apartados ?? 0 }}
                </h3>
                <small>{{ esVistaPrevia ? 'Apartados (Alto Rend.)' : 'Libres / Apartados' }}</small>
              </div>
            </div>
          </div>
          <div class="col-6 col-md-3">
            <div class="card border-info">
              <div class="card-body py-2">
                <h3 class="fw-bold text-info mb-0">{{ resultadoSorteo.resumen.directas }}</h3>
                <small>Directos (Exentos)</small>
              </div>
            </div>
          </div>
          <div class="col-6 col-md-3">
            <div class="card border-success">
              <div class="card-body py-2">
                <h3 class="fw-bold text-success mb-0">{{ resultadoSorteo.resumen.sorteo }}</h3>
                <small>Sorteo (Act. Mensual)</small>
              </div>
            </div>
          </div>
          <div class="col-6 col-md-3">
            <div class="card border-secondary">
              <div class="card-body py-2">
                <h3 class="fw-bold text-secondary mb-0">{{ resultadoSorteo.resumen.no_seleccionados }}</h3>
                <small>No Seleccionados</small>
              </div>
            </div>
          </div>
        </div>

        <!-- Buscador y filtro de vista -->
        <div class="d-flex flex-column flex-md-row justify-content-between gap-2 mb-3">
          <div class="btn-group">
            <button
              class="btn btn-sm"
              :class="tabActiva === 'asignados' ? 'btn-primary' : 'btn-outline-primary'"
              @click="tabActiva = 'asignados'"
            >
              Asignados ({{ todosAsignados.length }})
            </button>
            <button
              v-if="esVistaPrevia"
              class="btn btn-sm"
              :class="tabActiva === 'espera' ? 'btn-primary' : 'btn-outline-primary'"
              @click="tabActiva = 'espera'"
            >
              No Seleccionados ({{ resultadoSorteo.no_seleccionados.length }})
            </button>
          </div>
          <input
            v-model="filtroTabla"
            type="text"
            class="form-control form-control-sm w-auto"
            placeholder="Filtrar por nombre, matrícula o casillero..."
          />
        </div>

        <!-- Tabla de resultados -->
        <div class="table-responsive" style="max-height: 500px; overflow-y: auto;">
          <table v-if="tabActiva === 'asignados'" class="table table-sm table-striped align-middle">
            <thead class="table-dark sticky-top">
              <tr>
                <th>Casillero</th>
                <th>Matrícula</th>
                <th>Alumno</th>
                <th>Carrera</th>
                <th>Grado</th>
                <th>Grupo</th>
                <th>Tipo</th>
                <th>Actividades Mantenimiento</th>
                <th>Motivo</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in asignadosFiltrados" :key="item.matricula">
                <td><strong>#{{ item.numero_casillero }}</strong></td>
                <td>{{ item.matricula }}</td>
                <td>{{ item.alumno }}</td>
                <td><small>{{ normalizarCarrera(item.carrera, item.cuatrimestre) }}</small></td>
                <td>{{ item.cuatrimestre }}°</td>
                <td>{{ item.grupo }}</td>
                <td>
                  <span
                    class="badge"
                    :class="item.tipo === 'Excepción' ? 'bg-warning text-dark' : 'bg-success'"
                  >
                    {{ item.tipo }}
                  </span>
                </td>
                <td>
                  <span
                    class="badge"
                    :class="item.tipo === 'Excepción' ? 'bg-info text-dark' : 'bg-secondary'"
                  >
                    {{ item.tipo === 'Excepción' ? 'Exento (Alto Rend. / Manual)' : 'Participa (Último viernes)' }}
                  </span>
                </td>
                <td><small>{{ item.motivo }}</small></td>
              </tr>
            </tbody>
          </table>

          <table v-else class="table table-sm table-striped align-middle">
            <thead class="table-secondary sticky-top">
              <tr>
                <th>Matrícula</th>
                <th>Alumno</th>
                <th>Carrera</th>
                <th>Grado</th>
                <th>Grupo</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in esperaFiltrados" :key="item.matricula">
                <td>{{ item.matricula }}</td>
                <td>{{ item.alumno }}</td>
                <td><small>{{ normalizarCarrera(item.carrera, item.cuatrimestre) }}</small></td>
                <td>{{ item.cuatrimestre }}°</td>
                <td>{{ item.grupo }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- PASO 4: SORTEO EQUITATIVO DE ÁREAS DE LIMPIEZA Y MANTENIMIENTO POR MES -->
    <div v-if="resultadoSorteo" class="card shadow mb-5 border-info">
      <div class="card-header bg-info text-dark d-flex flex-column flex-lg-row justify-content-between align-items-center gap-2">
        <h5 class="mb-0 fw-bold">
          <i class="bi bi-calendar2-check-fill me-2"></i>
          4. Sorteo Equitativo de Limpieza y Mantenimiento (Último Viernes de cada Mes)
        </h5>
        <div class="d-flex flex-wrap gap-2">
          <button
            type="button"
            class="btn btn-dark btn-sm fw-bold"
            @click="generarSorteoMantenimiento(true)"
          >
            <i class="bi bi-shuffle me-1"></i>Sortear / Re-Sortear Áreas
          </button>
          <button
            v-if="calendarioMantenimiento.length"
            type="button"
            class="btn btn-light btn-sm fw-bold"
            @click="exportarMantenimientoCSV"
          >
            <i class="bi bi-file-earmark-spreadsheet me-1"></i>Exportar Rol CSV
          </button>
        </div>
      </div>

      <div class="card-body">
        <div class="alert alert-light border mb-3 small">
          <strong>Actividades obligatorias (último viernes de cada mes):</strong>
          Limpieza de salón o laboratorio (<strong>paredes, ventanas y pisos</strong>),
          <strong>lijado y barnizado</strong>, así como la <strong>verificación de butacas</strong> contenidas en el área asignada.
          <br />
          <strong>¿Quiénes participan?</strong> Exclusivamente los estudiantes asignados por <strong>sorteo aleatorio</strong> (por grupo).
          Los estudiantes de <strong>alto rendimiento (1 por grupo)</strong> y con <strong>asignación manual</strong> quedan <strong>exentos</strong>.
          Además, todos los demás estudiantes participarán en las actividades de la Academia conforme se requieran.
          <br />
          <strong>Vigilancia y apoyo:</strong> Las actividades serán supervisadas por el <strong>tutor de cada grupo</strong> para garantizar su correcta ejecución,
          así como por los 4 laboratoristas del área: <strong>Guadalupe Castro, Monserrat, Belén y Charly</strong>.
          <br />
          <strong>Declinación y baja voluntaria:</strong> Si el estudiante no está de acuerdo con las actividades, puede <strong>declinar la asignación</strong> del casillero. En caso de <strong>deserción voluntaria</strong>, deberá entregar el casillero.
        </div>

        <!-- Áreas participantes -->
        <div class="mb-3">
          <small class="fw-bold text-muted d-block mb-1">
            Áreas incluidas en el sorteo ({{ AREAS_MANTENIMIENTO.length }} áreas):
          </small>
          <div class="d-flex flex-wrap gap-1">
            <span
              v-for="area in AREAS_MANTENIMIENTO"
              :key="area"
              class="badge bg-light text-dark border"
            >
              {{ area }}
            </span>
          </div>
        </div>

        <!-- Tabla de rol equitativo por mes -->
        <div v-if="calendarioMantenimiento.length" class="table-responsive">
          <table class="table table-sm table-bordered table-hover align-middle mb-0">
            <thead class="table-dark text-center">
              <tr>
                <th class="text-start">Grupo</th>
                <th>Participan (Sorteo)</th>
                <th>Exentos (Directo)</th>
                <th v-for="mes in ultimosViernesPeriodo" :key="mes.etiqueta">
                  {{ mes.mesNombre }}<br />
                  <small class="fw-normal text-warning">{{ mes.fechaCorta }}</small>
                </th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="fila in calendarioMantenimiento" :key="fila.clave">
                <td>
                  <strong>{{ fila.clave }}</strong>
                  <div class="text-muted" style="font-size: 0.78rem;">{{ fila.carrera }}</div>
                </td>
                <td class="text-center">
                  <span class="badge bg-success">{{ fila.totalParticipantes }}</span>
                </td>
                <td class="text-center">
                  <span class="badge bg-warning text-dark">{{ fila.totalExentos }}</span>
                </td>
                <td
                  v-for="(area, idx) in fila.areasPorMes"
                  :key="idx"
                  class="text-center small"
                >
                  <span class="badge bg-primary-subtle text-primary-emphasis border border-primary-subtle text-wrap">
                    {{ area }}
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <p v-else class="text-muted mb-0">
          No hay grupos con alumnos asignados por sorteo aleatorio para generar el rol de mantenimiento.
        </p>
      </div>
    </div>

    <!-- MODAL DE CONTRASEÑA PARA CONFIRMAR Y APLICAR SORTEO -->
    <div
      v-if="showPasswordModal"
      class="modal fade show d-block"
      tabindex="-1"
      style="background: rgba(0, 0, 0, 0.6);"
    >
      <div class="modal-dialog modal-dialog-centered">
        <div class="modal-content shadow-lg border-danger">
          <div class="modal-header bg-danger text-white">
            <h5 class="modal-title">
              <i class="bi bi-shield-lock-fill me-2"></i>Confirmación de Seguridad
            </h5>
            <button type="button" class="btn-close btn-close-white" @click="cerrarModalPassword"></button>
          </div>
          <form @submit.prevent="confirmarConPassword">
            <div class="modal-body">
              <p class="mb-3">
                Esta acción <strong>borrará las asignaciones actuales</strong> y registrará el nuevo sorteo
                para <strong>{{ config.periodo }}</strong>. Ingresa la contraseña de autorización para continuar:
              </p>
              <label class="form-label fw-bold">Contraseña de Administrador</label>
              <input
                v-model="passwordInput"
                type="password"
                class="form-control form-control-lg"
                :class="{ 'is-invalid': errorPassword }"
                placeholder="Ingresa la contraseña..."
                autocomplete="off"
                required
                autofocus
              />
              <div v-if="errorPassword" class="invalid-feedback">
                Contraseña incorrecta. Operación cancelada.
              </div>
            </div>
            <div class="modal-footer">
              <button type="button" class="btn btn-secondary" @click="cerrarModalPassword">
                Cancelar
              </button>
              <button type="submit" class="btn btn-danger fw-bold" :disabled="aplicando">
                <i class="bi bi-check-circle me-1"></i>
                {{ aplicando ? 'Aplicando...' : 'Autorizar y Aplicar Sorteo' }}
              </button>
            </div>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import axios from 'axios'
import { toast } from 'vue3-toastify'
import { useRouter } from 'vue-router'

const router = useRouter()
const BASE_URL = 'https://back-end-casilleros.onrender.com'
const PASSWORD_AUTORIZACION = '307112815'

// 14 áreas oficiales para el sorteo equitativo de limpieza y mantenimiento
const AREAS_MANTENIMIENTO = [
  'Laboratorio de Automatización',
  'Laboratorio de Eléctrica',
  'Laboratorio de Electrónica',
  'Laboratorio de Ciencias Básicas',
  'Laboratorio de Manufactura y Metrología',
  'Aula 106',
  'Aula 107',
  'Aula 108',
  'Aula 109',
  'Aula 110',
  'Aula 111',
  'Aula 406',
  'Aula 407',
  'Aula 408'
]

const assignmentsActuales = ref([])
const excepciones = ref([])
const participantes = ref([])
const resumenCSV = ref(null)
const resultadoSorteo = ref(null)
const esVistaPrevia = ref(false)
const calendarioMantenimiento = ref([])

const cargando = ref(false)
const aplicando = ref(false)
const borrandoTodas = ref(false)
const tabActiva = ref('asignados')
const filtroTabla = ref('')

// Modal de seguridad
const showPasswordModal = ref(false)
const passwordInput = ref('')
const errorPassword = ref(false)

const year = new Date().getFullYear()
const periodosDisponibles = [
  `Enero - Abril ${year}`,
  `Mayo - Agosto ${year}`,
  `Septiembre - Diciembre ${year}`,
  `Enero - Abril ${year + 1}`
]

const config = ref({
  periodo: periodosDisponibles[3], // Enero - Abril 2027 por defecto
  total_casilleros: 170,
  lugares_apartados: 20,           // 20 lugares apartados directos (#1 al #20) para Alto Rendimiento
  en_uso: ''                       // Empiezan sin reclamar (rojo)
})

const nuevaExcepcion = ref({
  matricula: '',
  alumno: '',
  motivo: 'Alto Rendimiento Académico',
  numero_casillero_fijo: null
})

const excepcionesActivas = computed(() =>
  excepciones.value.filter(e => e.activa && e.cuatrimestres_restantes > 0)
)

const textoBajas = ref('')

const matriculasBaja = computed(() => {
  if (!textoBajas.value.trim()) return []
  return [...new Set(
    textoBajas.value
      .split(/[\s,;]+/)
      .map(m => m.trim())
      .filter(Boolean)
  )]
})

// --- CARGA MASIVA DE EXCEPCIONES POR MATRÍCULA ---
const textoExcepcionesMasivas = ref('')
const motivoMasivo = ref('Alto Rendimiento Académico')
const asignarCasilleroSecuencial = ref(false)
const casilleroInicioMasivo = ref(1)
const guardandoMasivo = ref(false)

const matriculasMasivas = computed(() => {
  if (!textoExcepcionesMasivas.value.trim()) return []
  return [...new Set(
    textoExcepcionesMasivas.value
      .split(/[\s,;]+/)
      .map(m => m.trim())
      .filter(Boolean)
  )]
})

const vistaPreviaMasiva = computed(() => {
  const existentes = new Set(excepciones.value.map(e => String(e.matricula).trim()))
  let contadorCasillero = Number(casilleroInicioMasivo.value) || 1

  return matriculasMasivas.value.map(mat => {
    // 1) Buscar primero en el CSV cargado (tiene grado/grupo actualizado)
    const enCSV = participantes.value.find(p => String(p.matricula).trim() === mat)
    // 2) Respaldo: buscar en casilleros actuales de la BD
    const enBD = !enCSV
      ? assignmentsActuales.value.find(a => String(a.matricula).trim() === mat)
      : null

    const encontrado = enCSV || enBD
    const yaExiste = existentes.has(mat)

    if (!encontrado) {
      return {
        matricula: mat,
        alumno: '',
        cuatrimestre: '',
        grupo: '',
        carrera: '',
        numero_casillero_fijo: null,
        estado: 'no_encontrado'
      }
    }

    const cuatrimestre = encontrado.cuatrimestre || encontrado.grado || ''
    const casilleroAsignado =
      !yaExiste && asignarCasilleroSecuencial.value ? contadorCasillero++ : null

    return {
      matricula: mat,
      alumno: encontrado.alumno || encontrado.nombre || '',
      cuatrimestre,
      grupo: encontrado.grupo || '',
      carrera: normalizarCarrera(encontrado.carrera, cuatrimestre),
      numero_casillero_fijo: casilleroAsignado,
      estado: yaExiste ? 'duplicado' : 'listo'
    }
  })
})

const listosParaAgregarMasivo = computed(() =>
  vistaPreviaMasiva.value.filter(i => i.estado === 'listo')
)

const yaRegistradosMasivo = computed(() =>
  vistaPreviaMasiva.value.filter(i => i.estado === 'duplicado')
)

const noEncontradosMasivo = computed(() =>
  vistaPreviaMasiva.value.filter(i => i.estado === 'no_encontrado')
)

async function agregarExcepcionesMasivas() {
  if (!listosParaAgregarMasivo.value.length) return

  guardandoMasivo.value = true
  let agregados = 0
  let errores = 0

  try {
    // Envío secuencial para no saturar el backend en Render
    for (const item of listosParaAgregarMasivo.value) {
      try {
        await axios.post(`${BASE_URL}/sorteo/excepciones`, {
          matricula: item.matricula,
          alumno: item.alumno,
          motivo: motivoMasivo.value,
          numero_casillero_fijo: item.numero_casillero_fijo
        })
        agregados++
      } catch (err) {
        errores++
      }
    }

    if (agregados > 0) {
      toast.success(`Se agregaron ${agregados} excepción(es) correctamente.`)
      textoExcepcionesMasivas.value = ''
      await cargarDatosIniciales()
    }
    if (errores > 0) {
      toast.warning(`${errores} matrícula(s) no se pudieron guardar.`)
    }
  } finally {
    guardandoMasivo.value = false
  }
}

const todosAsignados = computed(() => {
  if (!resultadoSorteo.value) return []
  return [
    ...resultadoSorteo.value.asignaciones_directas,
    ...resultadoSorteo.value.ganadores_sorteo
  ].sort((a, b) => a.numero_casillero - b.numero_casillero)
})

const asignadosFiltrados = computed(() => {
  const q = filtroTabla.value.trim().toLowerCase()
  if (!q) return todosAsignados.value
  return todosAsignados.value.filter(
    i =>
      i.alumno.toLowerCase().includes(q) ||
      i.matricula.toLowerCase().includes(q) ||
      String(i.numero_casillero).includes(q)
  )
})

const esperaFiltrados = computed(() => {
  if (!resultadoSorteo.value) return []
  const q = filtroTabla.value.trim().toLowerCase()
  if (!q) return resultadoSorteo.value.no_seleccionados
  return resultadoSorteo.value.no_seleccionados.filter(
    i => i.alumno.toLowerCase().includes(q) || i.matricula.toLowerCase().includes(q)
  )
})

// Calcula el último viernes de cada uno de los 4 meses del periodo seleccionado
const ultimosViernesPeriodo = computed(() => {
  const texto = (config.value.periodo || '').toLowerCase()
  const matchAnio = texto.match(/\d{4}/)
  const anio = matchAnio ? Number(matchAnio[0]) : new Date().getFullYear()

  let mesesIdx = [0, 1, 2, 3] // Enero - Abril
  if (texto.includes('mayo')) mesesIdx = [4, 5, 6, 7]
  else if (texto.includes('septiembre')) mesesIdx = [8, 9, 10, 11]

  const nombresMes = [
    'Enero', 'Febrero', 'Marzo', 'Abril', 'Mayo', 'Junio',
    'Julio', 'Agosto', 'Septiembre', 'Octubre', 'Noviembre', 'Diciembre'
  ]

  return mesesIdx.map(m => {
    const ultimoDia = new Date(anio, m + 1, 0)
    const diaSemana = ultimoDia.getDay() // 5 = Viernes
    const diff = diaSemana >= 5 ? diaSemana - 5 : diaSemana + 2
    ultimoDia.setDate(ultimoDia.getDate() - diff)

    const dia = String(ultimoDia.getDate()).padStart(2, '0')
    const mesNombre = nombresMes[m]
    return {
      mesNombre,
      fechaCorta: `Vie ${dia} ${mesNombre.slice(0, 3)} ${anio}`,
      etiqueta: `${mesNombre} (${dia}/${String(m + 1).padStart(2, '0')}/${anio})`
    }
  })
})

function barajar(lista) {
  const copia = [...lista]
  for (let i = copia.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[copia[i], copia[j]] = [copia[j], copia[i]]
  }
  return copia
}

function abreviarCarrera(carrera, cuatrimestre = 0) {
  if (Number(cuatrimestre) >= 6) return 'IMI'
  const c = (carrera || '').toLowerCase()
  if (c.includes('ingenier') || c === 'imi') return 'IMI'
  if (c.includes('petrolero')) return 'MP'
  if (c.includes('soldadura')) return 'MS'
  if (c.includes('industrial')) return 'MI'
  return carrera || 'MI'
}

function normalizarCarrera(carrera, cuatrimestre = 0) {
  if (Number(cuatrimestre) >= 6) return 'Ingeniería en Mantenimiento Industrial'
  return carrera || 'T.S.U. en Mantenimiento Industrial'
}

// Genera el sorteo equitativo de áreas por grupo para los 4 últimos viernes del cuatrimestre
function generarSorteoMantenimiento(mostrarNotificacion = true) {
  if (!resultadoSorteo.value || !todosAsignados.value.length) {
    calendarioMantenimiento.value = []
    return
  }

  // Agrupar todos los alumnos asignados para distinguir participantes (Sorteo) vs Exentos (Directo/Excepción)
  const gruposMap = new Map()
  for (const item of todosAsignados.value) {
    const sigla = abreviarCarrera(item.carrera, item.cuatrimestre)
    const clave = `${item.cuatrimestre}°${item.grupo} ${sigla}`
    if (!gruposMap.has(clave)) {
      gruposMap.set(clave, {
        clave,
        grado: Number(item.cuatrimestre),
        grupo: item.grupo,
        sigla,
        carrera: normalizarCarrera(item.carrera, item.cuatrimestre),
        totalParticipantes: 0,
        totalExentos: 0,
        areasPorMes: []
      })
    }
    const g = gruposMap.get(clave)
    if (item.tipo === 'Excepción') g.totalExentos++
    else g.totalParticipantes++
  }

  // Solo participan en mantenimiento los grupos que tienen al menos 1 alumno de sorteo aleatorio
  const gruposParticipantes = Array.from(gruposMap.values()).filter(g => g.totalParticipantes > 0)

  if (!gruposParticipantes.length) {
    calendarioMantenimiento.value = []
    return
  }

  // Distribución equitativa:
  // 1) Ningún grupo repite área en los 4 meses.
  // 2) Se priorizan las áreas con menos usos acumulados para cubrir las 14 áreas de forma balanceada.
  const usoGlobalArea = Object.fromEntries(AREAS_MANTENIMIENTO.map(a => [a, 0]))
  const historialPorGrupo = Object.fromEntries(gruposParticipantes.map(g => [g.clave, new Set()]))
  const ordenBase = barajar(gruposParticipantes)
  const totalMeses = ultimosViernesPeriodo.value.length

  for (let m = 0; m < totalMeses; m++) {
    const areasUsadasEnMes = new Set()
    // Rotación circular del orden de grupos cada mes para mayor equidad
    const rotacion = ordenBase.map((_, idx) => ordenBase[(idx + m) % ordenBase.length])

    for (const g of rotacion) {
      let candidatas = AREAS_MANTENIMIENTO.filter(
        a => !areasUsadasEnMes.has(a) && !historialPorGrupo[g.clave].has(a)
      )
      if (!candidatas.length) {
        candidatas = AREAS_MANTENIMIENTO.filter(a => !historialPorGrupo[g.clave].has(a))
      }
      if (!candidatas.length) {
        candidatas = [...AREAS_MANTENIMIENTO]
      }

      // Ordenar por menor uso global y desempatar aleatoriamente
      const barajadas = barajar(candidatas)
      barajadas.sort((a, b) => usoGlobalArea[a] - usoGlobalArea[b])

      const elegida = barajadas[0]
      areasUsadasEnMes.add(elegida)
      historialPorGrupo[g.clave].add(elegida)
      usoGlobalArea[elegida]++
      g.areasPorMes.push(elegida)
    }
  }

  // Ordenar visualmente por grado, sigla y grupo
  calendarioMantenimiento.value = gruposParticipantes.sort((a, b) => {
    if (a.grado !== b.grado) return a.grado - b.grado
    if (a.sigla !== b.sigla) return a.sigla.localeCompare(b.sigla)
    return a.grupo.localeCompare(b.grupo)
  })

  if (mostrarNotificacion) {
    toast.success('Sorteo equitativo de áreas de limpieza y mantenimiento generado.')
  }
}

async function cargarDatosIniciales() {
  try {
    const [resAsig, resExc] = await Promise.all([
      axios.get(`${BASE_URL}/assignments`),
      axios.get(`${BASE_URL}/sorteo/excepciones`)
    ])
    assignmentsActuales.value = resAsig.data || []
    excepciones.value = resExc.data || []

    // Cargar automáticamente el listado oficial desde la BD si hay casilleros asignados
    if (assignmentsActuales.value.length && !esVistaPrevia.value) {
      cargarListadoDesdeBD(false)
    }
  } catch (err) {
    toast.error('Error al cargar casilleros y excepciones')
  }
}

function cargarListadoDesdeBD(mostrarNotificacion = true) {
  if (!assignmentsActuales.value.length) {
    resultadoSorteo.value = null
    calendarioMantenimiento.value = []
    esVistaPrevia.value = false
    return
  }

  const directas = []
  const sorteo = []

  for (const a of assignmentsActuales.value) {
    const notas = a.notas || ''
    const notasLower = notas.toLowerCase()
    const esExcepcion =
      notasLower.includes('excepción') ||
      notasLower.includes('excepcion') ||
      notasLower.includes('alto rendimiento') ||
      notasLower.includes('chico') ||
      notasLower.includes('chica') ||
      notasLower.includes('aprovechamiento') ||
      notasLower.includes('directa') ||
      notasLower.includes('manual')

    let carrera = 'Mantenimiento Industrial'
    if (notas.includes(' - ')) {
      carrera = notas.split(' - ').slice(1).join(' - ').trim() || carrera
    }

    const registro = {
      matricula: a.matricula,
      alumno: a.alumno,
      carrera: normalizarCarrera(carrera, a.cuatrimestre),
      cuatrimestre: a.cuatrimestre,
      grupo: a.grupo,
      numero_casillero: a.numero_casillero,
      tipo: esExcepcion ? 'Excepción' : 'Sorteo Aleatorio',
      motivo: esExcepcion ? notas : 'Sorteo general',
      periodo: a.periodo || config.value.periodo
    }

    if (esExcepcion) directas.push(registro)
    else sorteo.push(registro)
  }

  directas.sort((a, b) => a.numero_casillero - b.numero_casillero)
  sorteo.sort((a, b) => a.numero_casillero - b.numero_casillero)

  const ocupados = directas.length + sorteo.length
  const libres = Math.max(config.value.total_casilleros - ocupados, 0)

  if (assignmentsActuales.value[0]?.periodo) {
    config.value.periodo = assignmentsActuales.value[0].periodo
  }

  resultadoSorteo.value = {
    asignaciones_directas: directas,
    ganadores_sorteo: sorteo,
    no_seleccionados: [],
    resumen: {
      total_casilleros: config.value.total_casilleros,
      directas: directas.length,
      sorteo: sorteo.length,
      apartados: libres,
      no_seleccionados: 0,
      casilleros_libres: libres
    }
  }

  esVistaPrevia.value = false
  tabActiva.value = 'asignados'
  generarSorteoMantenimiento(false)

  if (mostrarNotificacion) {
    toast.success(`Listado cargado desde la base de datos (${ocupados} asignados).`)
  }
}

function seleccionarAlumnoActual(e) {
  const mat = e.target.value
  const encontrado = assignmentsActuales.value.find(a => a.matricula === mat)
  if (encontrado) {
    nuevaExcepcion.value.matricula = encontrado.matricula
    nuevaExcepcion.value.alumno = encontrado.alumno
    nuevaExcepcion.value.numero_casillero_fijo = encontrado.numero_casillero
  }
}

async function agregarExcepcion() {
  try {
    await axios.post(`${BASE_URL}/sorteo/excepciones`, nuevaExcepcion.value)
    toast.success('Excepción guardada')
    nuevaExcepcion.value = {
      matricula: '',
      alumno: '',
      motivo: 'Alto Rendimiento Académico',
      numero_casillero_fijo: null
    }
    await cargarDatosIniciales()
  } catch (err) {
    toast.error(err.response?.data?.message || 'Error al guardar excepción')
  }
}

async function eliminarExcepcion(id) {
  if (!confirm('¿Eliminar esta excepción?')) return
  try {
    await axios.delete(`${BASE_URL}/sorteo/excepciones/${id}`)
    toast.success('Excepción eliminada')
    await cargarDatosIniciales()
  } catch (err) {
    toast.error('Error al eliminar excepción')
  }
}

async function eliminarTodasExcepciones() {
  if (!excepciones.value.length) return
  if (!confirm(`¿Seguro que deseas eliminar las ${excepciones.value.length} excepciones registradas?`)) return

  borrandoTodas.value = true
  let eliminadas = 0
  let errores = 0

  try {
    for (const exc of excepciones.value) {
      try {
        await axios.delete(`${BASE_URL}/sorteo/excepciones/${exc.id}`)
        eliminadas++
      } catch (err) {
        errores++
      }
    }

    if (eliminadas > 0) {
      toast.success(`Se eliminaron ${eliminadas} excepción(es).`)
      await cargarDatosIniciales()
    }
    if (errores > 0) {
      toast.warning(`${errores} excepción(es) no se pudieron eliminar.`)
    }
  } finally {
    borrandoTodas.value = false
  }
}

async function subirCSV(e) {
  const file = e.target.files[0]
  if (!file) return

  const formData = new FormData()
  formData.append('file', file)

  cargando.value = true
  try {
    const res = await axios.post(`${BASE_URL}/sorteo/cargar-csv`, formData)
    participantes.value = res.data.elegibles || []
    resumenCSV.value = res.data.resumen
    toast.success(`CSV cargado: ${res.data.resumen.total_elegibles} elegibles`)
  } catch (err) {
    toast.error(err.response?.data?.message || 'Error al leer el archivo CSV')
  } finally {
    cargando.value = false
  }
}

async function simularSorteo() {
  cargando.value = true
  try {
    const res = await axios.post(`${BASE_URL}/sorteo/simular`, {
      participantes: participantes.value,
      matriculas_baja: matriculasBaja.value,
      total_casilleros: config.value.total_casilleros,
      lugares_apartados: config.value.lugares_apartados,
      periodo: config.value.periodo
    })
    resultadoSorteo.value = res.data
    esVistaPrevia.value = true
    tabActiva.value = 'asignados'
    generarSorteoMantenimiento(false)
    toast.info('Vista previa del sorteo y rol de mantenimiento generados')
  } catch (err) {
    toast.error(err.response?.data?.message || 'Error al ejecutar sorteo')
  } finally {
    cargando.value = false
  }
}

function abrirModalPassword() {
  passwordInput.value = ''
  errorPassword.value = false
  showPasswordModal.value = true
}

function cerrarModalPassword() {
  showPasswordModal.value = false
  passwordInput.value = ''
  errorPassword.value = false
}

async function confirmarConPassword() {
  if (passwordInput.value.trim() !== PASSWORD_AUTORIZACION) {
    errorPassword.value = true
    toast.error('Contraseña incorrecta')
    return
  }

  errorPassword.value = false
  aplicando.value = true
  try {
    const res = await axios.post(`${BASE_URL}/sorteo/aplicar`, {
      asignaciones_directas: resultadoSorteo.value.asignaciones_directas,
      ganadores_sorteo: resultadoSorteo.value.ganadores_sorteo,
      periodo: config.value.periodo,
      en_uso: config.value.en_uso
    })
    toast.success(res.data.message)
    cerrarModalPassword()
    esVistaPrevia.value = false
    await cargarDatosIniciales()
    router.push('/dashboard')
  } catch (err) {
    toast.error(err.response?.data?.message || 'Error al aplicar el sorteo')
  } finally {
    aplicando.value = false
  }
}

function exportarResultadosCSV() {
  if (!todosAsignados.value.length) return

  const headers = [
    'Numero Casillero',
    'Matricula',
    'Nombre Completo',
    'Carrera',
    'Grado',
    'Grupo',
    'Tipo Asignacion',
    'Actividades Mantenimiento',
    'Motivo',
    'Periodo'
  ]

  const filas = todosAsignados.value.map(i => [
    i.numero_casillero,
    i.matricula,
    `"${(i.alumno || '').replace(/"/g, '""')}"`,
    `"${normalizarCarrera(i.carrera, i.cuatrimestre).replace(/"/g, '""')}"`,
    i.cuatrimestre,
    i.grupo,
    `"${i.tipo}"`,
    `"${i.tipo === 'Excepción' ? 'Exento (Alto Rendimiento / Manual)' : 'Participa (Ultimo viernes de cada mes)'}"`,
    `"${i.motivo}"`,
    `"${config.value.periodo}"`
  ])

  const csvContenido = '\uFEFF' + [headers.join(','), ...filas.map(f => f.join(','))].join('\n')
  const blob = new Blob([csvContenido], { type: 'text/csv;charset=utf-8;' })
  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = `Resultados_Sorteo_Casilleros_${config.value.periodo.replace(/\s+/g, '_')}.csv`
  link.click()
  URL.revokeObjectURL(url)
}

function exportarMantenimientoCSV() {
  if (!calendarioMantenimiento.value.length) return

  const headers = [
    'Grupo',
    'Carrera',
    'Alumnos Participantes (Sorteo)',
    'Alumnos Exentos (Alto Rendimiento / Manual)',
    ...ultimosViernesPeriodo.value.map(m => `${m.mesNombre} (${m.fechaCorta})`)
  ]

  const filas = calendarioMantenimiento.value.map(f => [
    `"${f.clave}"`,
    `"${f.carrera}"`,
    f.totalParticipantes,
    f.totalExentos,
    ...f.areasPorMes.map(a => `"${a}"`)
  ])

  const csvContenido = '\uFEFF' + [headers.join(','), ...filas.map(f => f.join(','))].join('\n')
  const blob = new Blob([csvContenido], { type: 'text/csv;charset=utf-8;' })
  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = `Rol_Limpieza_Mantenimiento_${config.value.periodo.replace(/\s+/g, '_')}.csv`
  link.click()
  URL.revokeObjectURL(url)
}

function exportarListadoPDF() {
  if (!todosAsignados.value.length) {
    toast.warning('No hay casilleros asignados para generar el PDF.')
    return
  }

  if (!calendarioMantenimiento.value.length) {
    generarSorteoMantenimiento(false)
  }

  // Agrupar beneficiados por Grado + Grupo + Carrera (6° en adelante unificado en IMI)
  const gruposMap = new Map()
  for (const item of todosAsignados.value) {
    const sigla = abreviarCarrera(item.carrera, item.cuatrimestre)
    const clave = `${item.cuatrimestre}°${item.grupo} ${sigla}`
    if (!gruposMap.has(clave)) {
      gruposMap.set(clave, {
        clave,
        grado: Number(item.cuatrimestre),
        grupo: item.grupo,
        sigla,
        carrera: normalizarCarrera(item.carrera, item.cuatrimestre),
        alumnos: []
      })
    }
    gruposMap.get(clave).alumnos.push(item)
  }

  const gruposOrdenados = Array.from(gruposMap.values()).sort((a, b) => {
    if (a.grado !== b.grado) return a.grado - b.grado
    if (a.sigla !== b.sigla) return a.sigla.localeCompare(b.sigla)
    return a.grupo.localeCompare(b.grupo)
  })

  gruposOrdenados.forEach(g => {
    g.alumnos.sort((a, b) => a.alumno.localeCompare(b.alumno))
  })

  const totalExentosPDF = todosAsignados.value.filter(a => a.tipo === 'Excepción').length
  const totalSorteoPDF = todosAsignados.value.length - totalExentosPDF

  const logoUrl = `${window.location.origin}/logos/Somos_Mantenimiento.png`
  const fechaGeneracion = new Date().toLocaleDateString('es-MX', {
    day: '2-digit',
    month: 'long',
    year: 'numeric'
  })

  // Bloque HTML del calendario equitativo de mantenimiento
  const encabezadosMesesHTML = ultimosViernesPeriodo.value
    .map(m => `<th>${m.mesNombre}<br /><span style="font-weight:400;font-size:8.5px;">${m.fechaCorta}</span></th>`)
    .join('')

  const filasMantenimientoHTML = calendarioMantenimiento.value
    .map(
      f => `
      <tr>
        <td><strong>${f.clave}</strong></td>
        <td style="text-align:center;">${f.totalParticipantes}</td>
        ${f.areasPorMes.map(a => `<td>${a}</td>`).join('')}
      </tr>`
    )
    .join('')

  const bloqueMantenimientoHTML = calendarioMantenimiento.value.length
    ? `
      <section class="mantenimiento-box">
        <h2 class="reglamento-title">Rol Equitativo de Limpieza y Mantenimiento (Último Viernes de cada Mes)</h2>
        <p class="mant-desc">
          <strong>Actividades a realizar:</strong> Limpieza de salón o laboratorio (<strong>paredes, ventanas y pisos</strong>),
          <strong>lijado y barnizado</strong>, así como la <strong>verificación de butacas</strong> contenidas en el área asignada.
          Participan únicamente los estudiantes asignados por <strong>sorteo aleatorio</strong>; los alumnos de
          <strong>alto rendimiento (1 por grupo)</strong> y con <strong>asignación manual</strong> están <strong>exentos</strong>.
          <br />
          <strong>Vigilancia y supervisión:</strong> Contarán con el apoyo y vigilancia del <strong>tutor de cada grupo</strong>
          y de los 4 laboratoristas del área: <strong>Guadalupe Castro, Monserrat, Belén y Charly</strong>.
        </p>
        <table>
          <thead>
            <tr>
              <th>Grupo</th>
              <th style="text-align:center;">Participan</th>
              ${encabezadosMesesHTML}
            </tr>
          </thead>
          <tbody>
            ${filasMantenimientoHTML}
          </tbody>
        </table>
      </section>`
    : ''

  const bloquesGruposHTML = gruposOrdenados
    .map(g => {
      const filas = g.alumnos
        .map(
          (al, idx) => `
          <tr>
            <td class="col-num">${idx + 1}</td>
            <td class="col-casillero"><span class="badge-casillero">#${al.numero_casillero}</span></td>
            <td class="col-mat">${al.matricula}</td>
            <td class="col-nombre">${al.alumno}</td>
            <td class="col-tipo">
              <span class="tag ${al.tipo === 'Excepción' ? 'tag-directo' : 'tag-sorteo'}">
                ${al.tipo === 'Excepción' ? 'Directo (Exento)' : 'Sorteo (Act. Mensual)'}
              </span>
            </td>
          </tr>`
        )
        .join('')

      return `
        <section class="grupo-card">
          <div class="grupo-header">
            <div>
              <span class="grupo-titulo">${g.clave}</span>
              <span class="grupo-carrera">${g.carrera}</span>
            </div>
            <span class="grupo-count">${g.alumnos.length} beneficiado(s)</span>
          </div>
          <table>
            <thead>
              <tr>
                <th class="col-num">#</th>
                <th class="col-casillero">Casillero</th>
                <th class="col-mat">Matrícula</th>
                <th class="col-nombre">Nombre del Estudiante</th>
                <th class="col-tipo">Asignación / Rol</th>
              </tr>
            </thead>
            <tbody>${filas}</tbody>
          </table>
        </section>`
    })
    .join('')

  const html = `<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <title>Listado Oficial de Casilleros - ${config.value.periodo}</title>
  <style>
    @page {
      size: letter;
      margin: 12mm 12mm 14mm 12mm;
    }
    * {
      box-sizing: border-box;
      -webkit-print-color-adjust: exact !important;
      print-color-adjust: exact !important;
    }
    body {
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      color: #1e293b;
      margin: 0;
      padding: 0;
      background: #ffffff;
      font-size: 11px;
      line-height: 1.4;
    }
    .hero {
      background: linear-gradient(135deg, #004d47 0%, #00796b 65%, #169889 100%);
      color: #ffffff;
      border-radius: 12px;
      padding: 18px 22px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 14px;
    }
    .hero-left {
      display: flex;
      align-items: center;
      gap: 14px;
    }
    .hero-logo {
      width: 56px;
      height: 56px;
      object-fit: contain;
      background: #ffffff;
      border-radius: 10px;
      padding: 5px;
    }
    .hero-kicker {
      font-size: 9.5px;
      text-transform: uppercase;
      letter-spacing: 1.2px;
      color: #a7f3d0;
      font-weight: 700;
    }
    .hero-title {
      font-size: 20px;
      font-weight: 800;
      margin: 2px 0;
    }
    .hero-sub {
      font-size: 11.5px;
      opacity: 0.95;
    }
    .hero-right {
      text-align: right;
      font-size: 10px;
    }
    .hashtag {
      display: inline-block;
      background: rgba(255, 255, 255, 0.18);
      padding: 4px 10px;
      border-radius: 20px;
      font-weight: 700;
      font-size: 11px;
      margin-bottom: 4px;
    }
    .alerta-fecha {
      background: #fef2f2;
      border: 1.5px solid #dc2626;
      border-left: 6px solid #dc2626;
      border-radius: 8px;
      padding: 10px 14px;
      margin-bottom: 12px;
    }
    .alerta-fecha strong {
      color: #b91c1c;
    }
    .reglamento-box, .mantenimiento-box {
      background: #f0fdfa;
      border: 1px solid #99f6e4;
      border-radius: 10px;
      padding: 12px 16px;
      margin-bottom: 16px;
      page-break-inside: avoid;
    }
    .mantenimiento-box {
      background: #f8fafc;
      border-color: #cbd5e1;
    }
    .mant-desc {
      margin: 0 0 8px 0;
      font-size: 10px;
      color: #334155;
    }
    .reglamento-title {
      color: #005a54;
      font-size: 12.5px;
      font-weight: 800;
      text-transform: uppercase;
      margin: 0 0 8px 0;
      letter-spacing: 0.5px;
      border-bottom: 1.5px solid #5eead4;
      padding-bottom: 4px;
    }
    .reglamento-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px 16px;
      margin: 0;
      padding-left: 16px;
    }
    .reglamento-grid li {
      margin-bottom: 3px;
      font-size: 10px;
    }
    .resumen-strip {
      display: flex;
      gap: 10px;
      margin-bottom: 14px;
    }
    .stat-pill {
      flex: 1;
      background: #f8fafc;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      padding: 8px 10px;
      text-align: center;
    }
    .stat-pill .num {
      font-size: 16px;
      font-weight: 800;
      color: #005a54;
    }
    .stat-pill .lbl {
      font-size: 9.5px;
      color: #475569;
      text-transform: uppercase;
    }
    .grupo-card {
      margin-bottom: 14px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      overflow: hidden;
      page-break-inside: avoid;
    }
    .grupo-header {
      background: #005a54;
      color: #ffffff;
      padding: 7px 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .grupo-titulo {
      font-size: 13px;
      font-weight: 800;
      margin-right: 8px;
    }
    .grupo-carrera {
      font-size: 10px;
      color: #ccfbf1;
    }
    .grupo-count {
      background: rgba(255, 255, 255, 0.2);
      padding: 2px 8px;
      border-radius: 12px;
      font-size: 10px;
      font-weight: 700;
    }
    table {
      width: 100%;
      border-collapse: collapse;
    }
    th {
      background: #e2f3f0;
      color: #0f3d39;
      font-size: 9.2px;
      text-transform: uppercase;
      padding: 5px 8px;
      text-align: left;
      border-bottom: 1px solid #99f6e4;
    }
    td {
      padding: 5px 8px;
      border-bottom: 1px solid #e2e8f0;
      font-size: 10px;
    }
    tbody tr:nth-child(even) {
      background: #f8fafc;
    }
    .col-num { width: 30px; text-align: center; color: #64748b; }
    .col-casillero { width: 74px; text-align: center; }
    .col-mat { width: 78px; font-family: Consolas, monospace; font-weight: 600; }
    .col-tipo { width: 122px; text-align: center; }
    .badge-casillero {
      display: inline-block;
      background: #00695c;
      color: #ffffff;
      font-weight: 800;
      padding: 2px 8px;
      border-radius: 12px;
      font-size: 10px;
    }
    .tag {
      display: inline-block;
      padding: 2px 7px;
      border-radius: 10px;
      font-size: 8.8px;
      font-weight: 700;
    }
    .tag-sorteo { background: #dcfce7; color: #166534; }
    .tag-directo { background: #fef3c7; color: #92400e; }
    .footer-inst {
      margin-top: 18px;
      padding-top: 10px;
      border-top: 2px solid #005a54;
      display: flex;
      justify-content: space-between;
      font-size: 9.5px;
      color: #475569;
    }
  </style>
</head>
<body>
  <header class="hero">
    <div class="hero-left">
      <img src="${logoUrl}" class="hero-logo" onerror="this.style.display='none'" />
      <div>
        <div class="hero-kicker">Universidad Tecnológica de Xicotepec de Juárez · División de Mantenimiento Industrial</div>
        <div class="hero-title">Listado de Casilleros Asignados por Grupo</div>
        <div class="hero-sub">Cuatrimestre ${config.value.periodo}</div>
      </div>
    </div>
    <div class="hero-right">
      <div class="hashtag">#TerritorioTigrillos</div><br />
      <span>Generado: ${fechaGeneracion}</span>
    </div>
  </header>

  <div class="alerta-fecha">
    <strong>ALTA OBLIGATORIA DE CASILLERO — FECHA LÍMITE: 15 DE ENERO DE 2027.</strong>
    Todos los alumnos con casillero asignado deberán acudir al <strong>Laboratorio de Automatización</strong> para dar de alta su asignación presentando:
    <strong>credencial escolar en mano</strong>, <strong>candado</strong>, <strong>fotografía de su casillero asignado</strong> y actualización de datos
    (<strong>Teléfono celular, Grupo y Tutor</strong>). De no realizar el alta antes de la fecha límite,
    <strong>la asignación será anulada automáticamente</strong> y se otorgará a otro estudiante.
  </div>

  <div class="reglamento-box">
    <h2 class="reglamento-title">Condiciones y Reglamento Obligatorio de Uso</h2>
    <ul class="reglamento-grid">
      <li><strong>Candado obligatorio:</strong> Todo estudiante asignado deberá colocar su propio candado para resguardar sus pertenencias.</li>
      <li><strong>Mantenimiento preventivo del casillero:</strong> Mantener el casillero limpio, ordenado y en óptimas condiciones físicas.</li>
      <li><strong>Limpieza y mantenimiento mensual (Último viernes de cada mes):</strong> Los grupos con alumnos asignados mediante <strong>sorteo aleatorio</strong> realizarán <strong>limpieza de salón (paredes, ventanas y pisos), lijado y barnizado, así como verificación de butacas</strong> en el área asignada por sorteo equitativo.</li>
      <li><strong>Exención por Alto Rendimiento y Asignación Manual:</strong> Los alumnos de <strong>alto rendimiento (1 por grupo)</strong> y aquellos con <strong>asignación manual/directa</strong> quedan <strong>exentos</strong> de las actividades mensuales de limpieza y mantenimiento como recompensa por su desempeño y cumplimiento con la Academia de Mantenimiento Industrial.</li>
      <li><strong>Vigilancia y apoyo en mantenimiento:</strong> Las actividades de limpieza y mantenimiento serán vigiladas y apoyadas por el <strong>tutor de cada grupo</strong> para su correcta realización, así como por los 4 laboratoristas del área: <strong>Guadalupe Castro, Monserrat, Belén y Charly</strong>.</li>
      <li><strong>Participación en la Academia:</strong> Todos los demás estudiantes participarán en las actividades de la Academia de Mantenimiento Industrial conforme se requieran.</li>
      <li><strong>Declinación de asignación:</strong> Si el estudiante no está de acuerdo con la realización de las actividades de limpieza y mantenimiento, puede declinar la asignación del casillero para que sea reasignado a otro alumno.</li>
      <li><strong>Deserción voluntaria:</strong> En caso de deserción voluntaria (baja), el estudiante deberá desocupar y entregar el casillero de manera inmediata en el Laboratorio de Automatización.</li>
      <li><strong>Uso compartido (máximo 3 personas):</strong> Se permite compartir el casillero con un máximo de <strong>3 estudiantes</strong>, exclusivamente de la División de Mantenimiento Industrial.</li>
      <li><strong>Uso exclusivo e intransferible:</strong> Uso exclusivo para estudiantes del área de Mantenimiento Industrial. Prohibido traspasarlo a terceros o permitir su uso a otras carreras.</li>
      <li><strong>Responsabilidad total:</strong> Durante toda la estancia, el titular es el único responsable del contenido y de las personas con quienes comparte el casillero.</li>
      <li><strong>Corte de candado prohibido sin autorización:</strong> Solo el <strong>titular</strong> puede solicitar el corte informando el motivo y deberá contar con un <strong>nuevo candado en mano</strong>.</li>
      <li><strong>Entrega al finalizar el cuatrimestre:</strong> Al término del cuatrimestre en curso, deberá desocuparse y entregarse el casillero para realizar la nueva asignación.</li>
      <li><strong>Asignación totalmente gratuita (sin costo):</strong> El uso del casillero <strong>no tiene ningún costo económico</strong> ni cuota de recuperación; sin embargo, como compromiso de uso, cada estudiante es responsable de dar <strong>mantenimiento preventivo y cuidado</strong> a su casillero asignado para conservarlo limpio, ordenado y en óptimas condiciones físicas.</li>
    </ul>
  </div>

  <div class="resumen-strip">
    <div class="stat-pill">
      <div class="num">${todosAsignados.value.length}</div>
      <div class="lbl">Estudiantes en Listado</div>
    </div>
    <div class="stat-pill">
      <div class="num">${gruposOrdenados.length}</div>
      <div class="lbl">Grupos Beneficiados</div>
    </div>
    <div class="stat-pill">
      <div class="num">${totalExentosPDF}</div>
      <div class="lbl">Alto Rendimiento / Directos (Exentos)</div>
    </div>
    <div class="stat-pill">
      <div class="num">${totalSorteoPDF}</div>
      <div class="lbl">Asignados por Sorteo</div>
    </div>
  </div>

  ${bloqueMantenimientoHTML}

  ${bloquesGruposHTML}

  <footer class="footer-inst">
    <div><strong>Universidad Tecnológica de Xicotepec de Juárez</strong> · División de Mantenimiento Industrial</div>
    <div>#TerritorioTigrillos · Laboratorio de Automatización</div>
  </footer>
</body>
</html>`

  const ventana = window.open('', '_blank', 'width=1000,height=800')
  if (!ventana) {
    toast.error('Tu navegador bloqueó la ventana emergente. Permite ventanas emergentes para descargar el PDF.')
    return
  }

  ventana.document.open()
  ventana.document.write(html)
  ventana.document.close()

  setTimeout(() => {
    ventana.focus()
    ventana.print()
  }, 500)
}

onMounted(() => cargarDatosIniciales())
</script>
