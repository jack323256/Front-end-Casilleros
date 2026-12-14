<template>
  <div class="container-fluid py-3">
    <h1 class="text-center mb-4 text-primary fw-bold">
      <i class="bi bi-shuffle me-2"></i>Sorteo Aleatorio de Casilleros
    </h1>

    <!-- PASO 1: EXCEPCIONES (RENOVACIÓN / ASIGNACIÓN DIRECTA) -->
    <div class="card shadow mb-4">
      <div class="card-header bg-dark text-white d-flex justify-content-between align-items-center">
        <h5 class="mb-0">1. Excepciones (Conservan casillero o asignación directa)</h5>
        <span class="badge bg-warning text-dark">{{ excepcionesActivas.length }} activas</span>
      </div>
      <div class="card-body">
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
              max="175"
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
      <div class="card-header bg-primary text-white">
        <h5 class="mb-0">2. Cargar Listado CSV de Alumnos y Configurar Sorteo</h5>
      </div>
      <div class="card-body">
        <div class="row g-3 align-items-end">
          <div class="col-12 col-md-4">
            <label class="form-label fw-bold">Archivo CSV del Área de Mantenimiento</label>
            <input type="file" accept=".csv" class="form-control" @change="subirCSV" />
            <small class="text-muted">Se excluyen automáticamente alumnos de 10° (Estadía).</small>
          </div>

          <div class="col-12 col-md-3">
            <label class="form-label fw-bold">Periodo Nuevo</label>
            <select v-model="config.periodo" class="form-select">
              <option v-for="p in periodosDisponibles" :key="p" :value="p">{{ p }}</option>
            </select>
          </div>

          <div class="col-6 col-md-2">
            <label class="form-label fw-bold">Total Casilleros</label>
            <input v-model.number="config.total_casilleros" type="number" min="1" class="form-control" />
          </div>

          <div class="col-6 col-md-3 d-grid">
            <button
              class="btn btn-warning fw-bold"
              :disabled="!participantes.length || cargando"
              @click="simularSorteo"
            >
              <i class="bi bi-dice-5 me-2"></i>
              {{ resultadoSorteo ? 'Volver a Sortear' : 'Ejecutar Sorteo (Vista Previa)' }}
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
              <small class="text-muted">Excluidos (10° Estadía)</small>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- PASO 3: RESULTADOS, EXPORTACIÓN Y CONFIRMACIÓN -->
    <div v-if="resultadoSorteo" class="card shadow mb-5">
      <div class="card-header bg-success text-white d-flex flex-column flex-md-row justify-content-between align-items-center gap-2">
        <h5 class="mb-0">3. Vista Previa del Sorteo — {{ config.periodo }}</h5>
        <div class="d-flex gap-2">
          <button class="btn btn-light btn-sm fw-bold" @click="exportarResultadosCSV">
            <i class="bi bi-file-earmark-spreadsheet me-1"></i>Exportar CSV
          </button>
          <button
            class="btn btn-danger btn-sm fw-bold"
            :disabled="aplicando"
            @click="aplicarSorteo"
          >
            <i class="bi bi-check-circle me-1"></i>
            {{ aplicando ? 'Aplicando...' : 'Confirmar y Aplicar a Base de Datos' }}
          </button>
        </div>
      </div>

      <div class="card-body">
        <div class="alert alert-warning py-2">
          <i class="bi bi-exclamation-triangle-fill me-2"></i>
          Al presionar <strong>Confirmar y Aplicar</strong>, se resetearán los casilleros actuales (excepto las excepciones activas) y se actualizarán automáticamente la <strong>Lista de Casilleros</strong> y el <strong>Dashboard</strong>.
        </div>

        <!-- Tarjetas de resumen del sorteo -->
        <div class="row g-3 text-center mb-4">
          <div class="col-6 col-md-3">
            <div class="card border-info">
              <div class="card-body py-2">
                <h3 class="fw-bold text-info mb-0">{{ resultadoSorteo.resumen.directas }}</h3>
                <small>Excepciones (Directos)</small>
              </div>
            </div>
          </div>
          <div class="col-6 col-md-3">
            <div class="card border-success">
              <div class="card-body py-2">
                <h3 class="fw-bold text-success mb-0">{{ resultadoSorteo.resumen.sorteo }}</h3>
                <small>Ganadores por Sorteo</small>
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
          <div class="col-6 col-md-3">
            <div class="card border-primary">
              <div class="card-body py-2">
                <h3 class="fw-bold text-primary mb-0">{{ resultadoSorteo.resumen.casilleros_libres }}</h3>
                <small>Casilleros Libres</small>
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
                <th>Motivo</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in asignadosFiltrados" :key="item.matricula">
                <td><strong>#{{ item.numero_casillero }}</strong></td>
                <td>{{ item.matricula }}</td>
                <td>{{ item.alumno }}</td>
                <td><small>{{ item.carrera }}</small></td>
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
                <td><small>{{ item.carrera }}</small></td>
                <td>{{ item.cuatrimestre }}°</td>
                <td>{{ item.grupo }}</td>
              </tr>
            </tbody>
          </table>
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

const assignmentsActuales = ref([])
const excepciones = ref([])
const participantes = ref([])
const resumenCSV = ref(null)
const resultadoSorteo = ref(null)

const cargando = ref(false)
const aplicando = ref(false)
const tabActiva = ref('asignados')
const filtroTabla = ref('')

const year = new Date().getFullYear()
const periodosDisponibles = [
  `Enero - Abril ${year}`,
  `Mayo - Agosto ${year}`,
  `Septiembre - Diciembre ${year}`,
  `Enero - Abril ${year + 1}`
]

const config = ref({
  periodo: periodosDisponibles[0],
  total_casilleros: 175,
  en_uso: 'Si'
})

const nuevaExcepcion = ref({
  matricula: '',
  alumno: '',
  motivo: 'Chico/Chica UTXJ',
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

async function cargarDatosIniciales() {
  try {
    const [resAsig, resExc] = await Promise.all([
      axios.get(`${BASE_URL}/assignments`),
      axios.get(`${BASE_URL}/sorteo/excepciones`)
    ])
    assignmentsActuales.value = resAsig.data || []
    excepciones.value = resExc.data || []
  } catch (err) {
    toast.error('Error al cargar casilleros y excepciones')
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
      motivo: 'Chico/Chica UTXJ',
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
    resultadoSorteo.value = null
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
      periodo: config.value.periodo
    })
    resultadoSorteo.value = res.data
    toast.info('Vista previa del sorteo generada')
  } catch (err) {
    toast.error(err.response?.data?.message || 'Error al ejecutar sorteo')
  } finally {
    cargando.value = false
  }
}

async function aplicarSorteo() {
  const ok = confirm(
    '¿Confirmas aplicar este sorteo? Se resetearán todos los casilleros actuales (conservando únicamente las excepciones) y se actualizarán Lista y Dashboard.'
  )
  if (!ok) return

  aplicando.value = true
  try {
    const res = await axios.post(`${BASE_URL}/sorteo/aplicar`, {
      asignaciones_directas: resultadoSorteo.value.asignaciones_directas,
      ganadores_sorteo: resultadoSorteo.value.ganadores_sorteo,
      periodo: config.value.periodo,
      en_uso: config.value.en_uso
    })
    toast.success(res.data.message)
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
    'Motivo',
    'Periodo'
  ]

  const filas = todosAsignados.value.map(i => [
    i.numero_casillero,
    i.matricula,
    `"${(i.alumno || '').replace(/"/g, '""')}"`,
    `"${(i.carrera || '').replace(/"/g, '""')}"`,
    i.cuatrimestre,
    i.grupo,
    `"${i.tipo}"`,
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

onMounted(() => cargarDatosIniciales())
</script>
