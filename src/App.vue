<template>
  <div>
    <!-- ── HEADER ── -->
    <header class="header">
      <p class="header__eyebrow">REST Countries API · Vue 3</p>
      <h1 class="header__title">Explorador de Países</h1>
      <p class="header__subtitle">Información actualizada de {{ totalPaises }} naciones del mundo</p>
    </header>

    <!-- ── CONTROLES ── -->
    <div class="controls">
      <!-- v-model: campo de búsqueda por nombre -->
      <div class="search-wrap">
        <span class="search-icon">🔍</span>
        <input
          v-model="busqueda"
          class="search-input"
          type="text"
          placeholder="Buscar país por nombre..."
        />
      </div>

      <!-- v-model: selector de región -->
      <select v-model="regionFiltro" class="region-select">
        <option value="">Todas las regiones</option>
        <option v-for="region in regiones" :key="region" :value="region">
          {{ region }}
        </option>
      </select>

      <p class="stats-badge">
        Mostrando <span>{{ paisesFiltrados.length }}</span> países
      </p>
    </div>

    <!-- ── ESTADO: CARGANDO ── -->
    <div v-if="cargando" class="state-screen">
      <div class="loader"></div>
      <p class="state-title">Cargando países...</p>
      <p class="state-sub">Obteniendo datos desde REST Countries API</p>
    </div>

    <!-- ── ESTADO: ERROR ── -->
    <div v-else-if="error" class="state-screen">
      <span class="error-icon">🌐</span>
      <p class="state-title">No fue posible obtener los datos de la API</p>
      <p class="state-sub">{{ error }}</p>
    </div>

    <!-- ── ESTADO: SIN RESULTADOS ── -->
    <div v-else-if="paisesFiltrados.length === 0" class="state-screen">
      <span class="error-icon">🗺️</span>
      <p class="state-title">Sin resultados</p>
      <p class="state-sub">No se encontraron países con ese filtro.</p>
    </div>

    <!-- ── LISTA DE PAÍSES (v-for) ── -->
    <main v-else class="countries-grid">
      <CountryCard
        v-for="pais in paisesFiltrados"
        :key="pais.cca3"
        :pais="pais"
      />
    </main>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import CountryCard from './components/CountryCard.vue'

// ── Estado reactivo ──────────────────────────────────────────
const paises   = ref([])   // Todos los países obtenidos de la API
const cargando = ref(true) // Indicador de carga
const error    = ref(null) // Mensaje de error si la petición falla

const busqueda    = ref('')  // v-model: campo de búsqueda
const regionFiltro = ref('') // v-model: selector de región

// ── Consumo de API con fetch() ───────────────────────────────
const API_URL = 'https://restcountries.com/v3.1/all?fields=name,flags,capital,region,subregion,population,languages,currencies,cca3'

onMounted(async () => {
  try {
    const response = await fetch(API_URL)

    if (!response.ok) {
      throw new Error(`Error HTTP ${response.status}: ${response.statusText}`)
    }

    const datos = await response.json()

    // Ordenar países alfabéticamente
    paises.value = datos.sort((a, b) =>
      (a.name?.common || '').localeCompare(b.name?.common || '')
    )
  } catch (err) {
    error.value = err.message || 'Error desconocido al conectar con la API.'
  } finally {
    cargando.value = false
  }
})

// ── Computed: lista de regiones únicas ──────────────────────
const regiones = computed(() => {
  const set = new Set(paises.value.map(p => p.region).filter(Boolean))
  return [...set].sort()
})

// ── Computed: países filtrados ───────────────────────────────
const paisesFiltrados = computed(() => {
  const termino = busqueda.value.toLowerCase().trim()
  const region  = regionFiltro.value

  return paises.value.filter(pais => {
    const nombreOk = !termino || pais.name?.common?.toLowerCase().includes(termino)
    const regionOk = !region  || pais.region === region
    return nombreOk && regionOk
  })
})

// ── Computed: total de países ────────────────────────────────
const totalPaises = computed(() => paises.value.length)
</script>
