<template>
  <div class="country-card">
    <img
      class="card-flag"
      :src="pais.flags?.svg || pais.flags?.png"
      :alt="`Bandera de ${pais.name?.common}`"
      loading="lazy"
    />
    <div class="card-body">
      <h2 class="card-name">{{ pais.name?.common }}</h2>

      <div class="card-info">
        <div class="info-row">
          <span class="info-label">Capital</span>
          <span class="info-value">{{ capital }}</span>
        </div>
        <div class="info-row">
          <span class="info-label">Región</span>
          <span class="info-value">{{ pais.region || '—' }}</span>
        </div>
        <div class="info-row">
          <span class="info-label">Población</span>
          <span class="info-value">{{ poblacion }}</span>
        </div>
        <div class="info-row">
          <span class="info-label">Idioma</span>
          <span class="info-value">{{ idioma }}</span>
        </div>
      </div>

      <span class="card-region-tag">{{ pais.subregion || pais.region }}</span>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  pais: {
    type: Object,
    required: true
  }
})

const capital = computed(() => {
  const caps = props.pais.capital
  if (!caps || caps.length === 0) return '—'
  return caps[0]
})

const poblacion = computed(() => {
  const pop = props.pais.population
  if (!pop) return '—'
  if (pop >= 1_000_000_000) return (pop / 1_000_000_000).toFixed(1) + 'B'
  if (pop >= 1_000_000)     return (pop / 1_000_000).toFixed(1) + 'M'
  if (pop >= 1_000)         return (pop / 1_000).toFixed(1) + 'K'
  return pop.toString()
})

const idioma = computed(() => {
  const langs = props.pais.languages
  if (!langs) return '—'
  const valores = Object.values(langs)
  return valores.slice(0, 2).join(', ')
})
</script>
