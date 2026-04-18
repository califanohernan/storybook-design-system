<template>
  <q-page class="ds-page">

    <!-- Header -->
    <section class="ds-header">
      <h1>Storybook Design System</h1>
      <p>Tokens, componentes y estilos base del producto.</p>
    </section>

    <!-- Colors -->
    <section class="ds-section">
      <h2>Colores</h2>
      <div class="ds-grid">
        <div v-for="color in colors" :key="color.name" class="ds-token-card">
          <div class="ds-color-swatch" :style="{ background: color.value }"></div>
          <p class="ds-token-name">{{ color.name }}</p>
          <p class="ds-token-value">{{ color.value }}</p>
        </div>
      </div>
    </section>

    <!-- Typography -->
    <section class="ds-section">
      <h2>Tipografía</h2>
      <div class="ds-type-list">
        <div v-for="size in typeSizes" :key="size.name" class="ds-type-row">
          <span class="ds-token-meta">{{ size.name }} — {{ size.value }}</span>
          <span :style="{ fontSize: size.value }">Storybook Design System</span>
        </div>
      </div>
    </section>

    <!-- Spacing -->
    <section class="ds-section">
      <h2>Espaciado</h2>
      <div class="ds-spacing-list">
        <div v-for="space in spacing" :key="space.name" class="ds-spacing-row">
          <span class="ds-token-meta">{{ space.name }} — {{ space.value }}</span>
          <div class="ds-spacing-bar" :style="{ width: space.value }"></div>
        </div>
      </div>
    </section>

    <!-- Buttons -->
<section class="ds-section">
  <h2>Botones</h2>

  <div class="ds-subsection">
    <h3>Variantes</h3>
    <div class="ds-row">
      <q-btn label="Primary" color="primary" />
      <q-btn label="Secondary" color="secondary" />
      <q-btn label="Accent" color="accent" />
      <q-btn label="Positive" color="positive" />
      <q-btn label="Negative" color="negative" />
    </div>
  </div>

  <div class="ds-subsection">
    <h3>Estilos</h3>
    <div class="ds-row">
      <q-btn label="Default" color="primary" />
      <q-btn label="Outline" color="primary" outline />
      <q-btn label="Flat" color="primary" flat />
      <q-btn label="Rounded" color="primary" rounded />
      <q-btn label="Unelevated" color="primary" unelevated />
    </div>
  </div>

  <div class="ds-subsection">
    <h3>Tamaños</h3>
    <div class="ds-row items-center">
      <q-btn label="XS" color="primary" size="xs" />
      <q-btn label="SM" color="primary" size="sm" />
      <q-btn label="MD" color="primary" size="md" />
      <q-btn label="LG" color="primary" size="lg" />
      <q-btn label="XL" color="primary" size="xl" />
    </div>
  </div>

  <div class="ds-subsection">
    <h3>Con íconos</h3>
    <div class="ds-row">
      <q-btn label="Buscar" color="primary" icon="search" />
      <q-btn label="Agregar" color="secondary" icon="add" />
      <q-btn label="Eliminar" color="negative" icon="delete" />
      <q-btn icon="favorite" color="primary" round />
      <q-btn icon="share" color="secondary" round flat />
    </div>
  </div>

  <div class="ds-subsection">
    <h3>Estados</h3>
    <div class="ds-row">
      <q-btn label="Normal" color="primary" />
      <q-btn label="Disabled" color="primary" disable />
      <q-btn label="Loading" color="primary" loading />
    </div>
  </div>

</section>


<!-- Inputs -->
<section class="ds-section">
  <h2>Inputs</h2>

  <div class="ds-subsection">
    <h3>Variantes</h3>
    <div class="ds-col">
      <q-input v-model="text" label="Default" />
      <q-input v-model="text" label="Outlined" outlined />
      <q-input v-model="text" label="Filled" filled />
      <q-input v-model="text" label="Standout" standout />
      <q-input v-model="text" label="Borderless" borderless />
    </div>
  </div>

  <div class="ds-subsection">
    <h3>Estados</h3>
    <div class="ds-col">
      <q-input v-model="text" label="Normal" outlined />
      <q-input v-model="text" label="Disabled" outlined disable />
      <q-input v-model="text" label="Readonly" outlined readonly />
      <q-input v-model="text" label="Con error" outlined error error-message="Este campo es requerido" />
    </div>
  </div>

  <div class="ds-subsection">
    <h3>Con íconos</h3>
    <div class="ds-col">
      <q-input v-model="text" label="Con ícono izquierdo" outlined prepend-icon="search">
        <template #prepend>
          <q-icon name="search" />
        </template>
      </q-input>
      <q-input v-model="text" label="Con ícono derecho" outlined>
        <template #append>
          <q-icon name="visibility" />
        </template>
      </q-input>
      <q-input v-model="text" label="Con hint" outlined hint="Texto de ayuda debajo del campo" />
    </div>
  </div>

</section>


<!-- Cards -->
<section class="ds-section">
  <h2>Cards</h2>

  <div class="ds-subsection">
    <h3>Variantes</h3>
    <div class="ds-row">

      <!-- Card básica -->
      <q-card class="ds-card">
        <q-card-section>
          <div class="text-h6">Card básica</div>
          <div class="text-subtitle2">Subtítulo de la card</div>
        </q-card-section>
        <q-card-section>
          Contenido de la card. Podés poner texto, imágenes o cualquier elemento.
        </q-card-section>
      </q-card>

      <!-- Card con acciones -->
      <q-card class="ds-card">
        <q-card-section>
          <div class="text-h6">Card con acciones</div>
          <div class="text-subtitle2">Subtítulo de la card</div>
        </q-card-section>
        <q-card-section>
          Contenido de la card con botones de acción al pie.
        </q-card-section>
        <q-card-actions align="right">
          <q-btn flat label="Cancelar" color="primary" />
          <q-btn label="Confirmar" color="primary" />
        </q-card-actions>
      </q-card>

      <!-- Card con imagen -->
      <q-card class="ds-card">
        <q-img src="https://cdn.quasar.dev/img/mountains.jpg" height="140px" />
        <q-card-section>
          <div class="text-h6">Card con imagen</div>
          <div class="text-subtitle2">Subtítulo de la card</div>
        </q-card-section>
        <q-card-actions align="right">
          <q-btn flat round icon="favorite" color="negative" />
          <q-btn flat round icon="share" color="primary" />
        </q-card-actions>
      </q-card>

    </div>
  </div>

  <div class="ds-subsection">
    <h3>Estilos</h3>
    <div class="ds-row">
      <q-card class="ds-card">
        <q-card-section>
          <div class="text-h6">Default</div>
          <div class="text-body2">Card con sombra por defecto</div>
        </q-card-section>
      </q-card>

      <q-card class="ds-card" flat bordered>
        <q-card-section>
          <div class="text-h6">Flat + Bordered</div>
          <div class="text-body2">Sin sombra, con borde</div>
        </q-card-section>
      </q-card>

      <q-card class="ds-card" flat>
        <q-card-section>
          <div class="text-h6">Flat</div>
          <div class="text-body2">Sin sombra, sin borde</div>
        </q-card-section>
      </q-card>
    </div>
  </div>

</section>


<!-- Badges y Chips -->
<section class="ds-section">
  <h2>Badges y Chips</h2>

  <div class="ds-subsection">
    <h3>Badges</h3>
    <div class="ds-row items-center">
      <q-badge color="primary" label="Primary" />
      <q-badge color="secondary" label="Secondary" />
      <q-badge color="accent" label="Accent" />
      <q-badge color="positive" label="Positive" />
      <q-badge color="negative" label="Negative" />
      <q-badge color="warning" label="Warning" />
      <q-badge color="info" label="Info" />
    </div>
  </div>

  <div class="ds-subsection">
    <h3>Badges con ícono</h3>
    <div class="ds-row items-center">
      <q-btn color="primary" label="Notificaciones">
        <q-badge color="negative" floating label="3" />
      </q-btn>
      <q-btn color="secondary" icon="mail">
        <q-badge color="negative" floating label="12" />
      </q-btn>
    </div>
  </div>

  <div class="ds-subsection">
    <h3>Chips</h3>
    <div class="ds-row items-center">
      <q-chip label="Default" />
      <q-chip label="Primary" color="primary" text-color="white" />
      <q-chip label="Secondary" color="secondary" text-color="white" />
      <q-chip label="Positive" color="positive" text-color="white" />
      <q-chip label="Negative" color="negative" text-color="white" />
    </div>
  </div>

  <div class="ds-subsection">
    <h3>Chips con íconos y acciones</h3>
    <div class="ds-row items-center">
      <q-chip icon="flight" label="Vuelos" color="primary" text-color="white" />
      <q-chip icon="hotel" label="Hoteles" color="secondary" text-color="white" />
      <q-chip label="Removible" color="primary" text-color="white" removable @remove="() => {}" />
      <q-chip label="Seleccionable" color="primary" text-color="white" selected />
    </div>
  </div>

</section>


<!-- Forms -->
<section class="ds-section">
  <h2>Forms</h2>

  <div class="ds-subsection">
    <h3>Select</h3>
    <div class="ds-col">
      <q-select v-model="selected" :options="options" label="Default" />
      <q-select v-model="selected" :options="options" label="Outlined" outlined />
      <q-select v-model="selected" :options="options" label="Filled" filled />
      <q-select v-model="selected" :options="options" label="Disabled" outlined disable />
    </div>
  </div>

  <div class="ds-subsection">
    <h3>Checkbox</h3>
    <div class="ds-col">
      <q-checkbox v-model="check1" label="Opción 1" />
      <q-checkbox v-model="check2" label="Opción 2" color="secondary" />
      <q-checkbox v-model="check3" label="Deshabilitado" disable />
    </div>
  </div>

  <div class="ds-subsection">
    <h3>Radio</h3>
    <div class="ds-col">
      <q-radio v-model="radio" val="op1" label="Opción 1" />
      <q-radio v-model="radio" val="op2" label="Opción 2" color="secondary" />
      <q-radio v-model="radio" val="op3" label="Deshabilitado" disable />
    </div>
  </div>

  <div class="ds-subsection">
    <h3>Toggle</h3>
    <div class="ds-row items-center">
      <q-toggle v-model="toggle1" label="Default" />
      <q-toggle v-model="toggle2" label="Secondary" color="secondary" />
      <q-toggle v-model="toggle3" label="Deshabilitado" disable />
    </div>
  </div>

</section>


<!-- Alerts / Notifications -->
<section class="ds-section">
  <h2>Alerts y Notifications</h2>

  <div class="ds-subsection">
    <h3>Banners</h3>
    <div class="ds-col" style="max-width: 100%">
      <q-banner class="bg-positive text-white">
        <template #avatar>
          <q-icon name="check_circle" />
        </template>
        Operación realizada con éxito.
      </q-banner>

      <q-banner class="bg-negative text-white">
        <template #avatar>
          <q-icon name="error" />
        </template>
        Ocurrió un error. Por favor intentá de nuevo.
      </q-banner>

      <q-banner class="bg-warning text-dark">
        <template #avatar>
          <q-icon name="warning" />
        </template>
        Atención: revisá los datos antes de continuar.
      </q-banner>

      <q-banner class="bg-info text-white">
        <template #avatar>
          <q-icon name="info" />
        </template>
        Información importante para el usuario.
      </q-banner>
    </div>
  </div>

  <div class="ds-subsection">
    <h3>Banners con acciones</h3>
    <div class="ds-col" style="max-width: 100%">
      <q-banner class="bg-primary text-white">
        <template #avatar>
          <q-icon name="cloud_upload" />
        </template>
        Tu sesión está por expirar. ¿Querés continuar?
        <template #action>
          <q-btn flat label="Cerrar sesión" color="white" />
          <q-btn flat label="Continuar" color="white" />
        </template>
      </q-banner>
    </div>
  </div>

  <div class="ds-subsection">
    <h3>Notify (toasts)</h3>
    <div class="ds-row">
      <q-btn label="Éxito" color="positive" @click="notifySuccess" />
      <q-btn label="Error" color="negative" @click="notifyError" />
      <q-btn label="Advertencia" color="warning" text-color="dark" @click="notifyWarning" />
      <q-btn label="Info" color="info" @click="notifyInfo" />
    </div>
  </div>

</section>


<!-- Tables -->
<section class="ds-section">
  <h2>Tables</h2>

  <div class="ds-subsection">
    <h3>Tabla básica</h3>
    <q-table
      :rows="tableRows"
      :columns="tableColumns"
      row-key="id"
    />
  </div>

  <div class="ds-subsection">
    <h3>Con búsqueda y paginación</h3>
    <q-table
      :rows="tableRows"
      :columns="tableColumns"
      row-key="id"
      :filter="filter"
      :rows-per-page-options="[5, 10, 20]"
    >
      <template #top-right>
        <q-input v-model="filter" placeholder="Buscar..." outlined dense>
          <template #append>
            <q-icon name="search" />
          </template>
        </q-input>
      </template>
    </q-table>
  </div>

  <div class="ds-subsection">
    <h3>Con selección</h3>
    <q-table
      :rows="tableRows"
      :columns="tableColumns"
      row-key="id"
      selection="multiple"
      v-model:selected="tableSelected"
    />
  </div>

</section>


<!-- Dialogs -->
<section class="ds-section">
  <h2>Dialogs</h2>

  <div class="ds-subsection">
    <h3>Variantes</h3>
    <div class="ds-row">
      <q-btn label="Dialog básico" color="primary" @click="dialogBasic = true" />
      <q-btn label="Dialog con form" color="secondary" @click="dialogForm = true" />
      <q-btn label="Dialog de confirmación" color="negative" @click="dialogConfirm = true" />
    </div>
  </div>

  <!-- Dialog básico -->
  <q-dialog v-model="dialogBasic">
    <q-card style="min-width: 400px">
      <q-card-section>
        <div class="text-h6">Dialog básico</div>
      </q-card-section>
      <q-card-section>
        Contenido del dialog. Podés poner cualquier información aquí.
      </q-card-section>
      <q-card-actions align="right">
        <q-btn flat label="Cerrar" color="primary" v-close-popup />
      </q-card-actions>
    </q-card>
  </q-dialog>

  <!-- Dialog con form -->
  <q-dialog v-model="dialogForm">
    <q-card style="min-width: 480px">
      <q-card-section>
        <div class="text-h6">Nuevo pasajero</div>
      </q-card-section>
      <q-card-section>
        <div class="ds-col">
          <q-input v-model="text" label="Nombre completo" outlined />
          <q-input v-model="text" label="Email" outlined />
          <q-input v-model="text" label="Destino" outlined />
        </div>
      </q-card-section>
      <q-card-actions align="right">
        <q-btn flat label="Cancelar" color="primary" v-close-popup />
        <q-btn label="Guardar" color="primary" v-close-popup />
      </q-card-actions>
    </q-card>
  </q-dialog>

  <!-- Dialog de confirmación -->
  <q-dialog v-model="dialogConfirm">
    <q-card style="min-width: 400px">
      <q-card-section class="row items-center">
        <q-icon name="warning" color="negative" size="32px" class="q-mr-md" />
        <div>
          <div class="text-h6">¿Confirmás la acción?</div>
          <div class="text-body2 text-grey">Esta acción no se puede deshacer.</div>
        </div>
      </q-card-section>
      <q-card-actions align="right">
        <q-btn flat label="Cancelar" color="primary" v-close-popup />
        <q-btn label="Confirmar" color="negative" v-close-popup />
      </q-card-actions>
    </q-card>
  </q-dialog>

</section>



<!-- Navigation -->
<section class="ds-section">
  <h2>Navigation</h2>

  <div class="ds-subsection">
    <h3>Tabs</h3>
    <q-tabs v-model="activeTab" color="primary" align="left">
      <q-tab name="vuelos" icon="flight" label="Vuelos" />
      <q-tab name="hoteles" icon="hotel" label="Hoteles" />
      <q-tab name="cruceros" icon="directions_boat" label="Cruceros" />
      <q-tab name="paquetes" icon="luggage" label="Paquetes" />
    </q-tabs>
    <q-separator />
    <q-tab-panels v-model="activeTab" animated>
      <q-tab-panel name="vuelos">
        <div class="text-body1">Contenido de Vuelos</div>
      </q-tab-panel>
      <q-tab-panel name="hoteles">
        <div class="text-body1">Contenido de Hoteles</div>
      </q-tab-panel>
      <q-tab-panel name="cruceros">
        <div class="text-body1">Contenido de Cruceros</div>
      </q-tab-panel>
      <q-tab-panel name="paquetes">
        <div class="text-body1">Contenido de Paquetes</div>
      </q-tab-panel>
    </q-tab-panels>
  </div>

  <div class="ds-subsection">
    <h3>Tabs variantes</h3>
    <q-tabs v-model="activeTab" color="primary" align="left" dense>
      <q-tab name="vuelos" label="Vuelos" />
      <q-tab name="hoteles" label="Hoteles" />
      <q-tab name="cruceros" label="Cruceros" />
    </q-tabs>
    <q-separator />
    <q-tabs v-model="activeTab" color="secondary" align="left" indicator-color="secondary">
      <q-tab name="vuelos" label="Vuelos" />
      <q-tab name="hoteles" label="Hoteles" />
      <q-tab name="cruceros" label="Cruceros" />
    </q-tabs>
  </div>

  <div class="ds-subsection">
    <h3>Breadcrumbs</h3>
    <div class="ds-col">
      <q-breadcrumbs>
        <q-breadcrumbs-el label="Inicio" icon="home" />
        <q-breadcrumbs-el label="Destinos" icon="flight" />
        <q-breadcrumbs-el label="Caribe" />
      </q-breadcrumbs>

      <q-breadcrumbs active-color="primary" separator=">">
        <q-breadcrumbs-el label="Inicio" icon="home" />
        <q-breadcrumbs-el label="Reservas" />
        <q-breadcrumbs-el label="Detalle" />
      </q-breadcrumbs>

      <q-breadcrumbs active-color="secondary" separator="•">
        <q-breadcrumbs-el label="Inicio" />
        <q-breadcrumbs-el label="Paquetes" />
        <q-breadcrumbs-el label="Europa" />
        <q-breadcrumbs-el label="España" />
      </q-breadcrumbs>
    </div>
  </div>

  <div class="ds-subsection">
    <h3>Pagination</h3>
    <div class="ds-col">
      <q-pagination v-model="currentPage" :max="10" color="primary" />
      <q-pagination v-model="currentPage" :max="10" color="secondary" boundary-links />
      <q-pagination v-model="currentPage" :max="10" color="primary" direction-links boundary-links />
    </div>
  </div>

</section>





  </q-page>
</template>

<script setup>
const colors = [
  { name: 'primary',   value: '#12539d' },
  { name: 'secondary', value: '#3cb0e0' },
  { name: 'accent',    value: '#9c27b0' },
  { name: 'positive',  value: '#21ba45' },
  { name: 'negative',  value: '#c10015' },
  { name: 'info',      value: '#31ccec' },
  { name: 'warning',   value: '#f2c037' },
  { name: 'dark',      value: '#1d1d1d' },
  { name: 'light',     value: '#bdbdbd' },
  { name: 'faded',     value: '#777777' },
  { name: 'red',       value: '#f44336' },
]

const typeSizes = [
  { name: 'xs',   value: '10px' },
  { name: 'sm',   value: '12px' },
  { name: 'md',   value: '14px' },
  { name: 'base', value: '16px' },
  { name: 'lg',   value: '18px' },
  { name: 'xl',   value: '20px' },
  { name: '2xl',  value: '24px' },
  { name: '3xl',  value: '30px' },
  { name: '4xl',  value: '36px' },
]

const spacing = [
  { name: 'xs',  value: '4px' },
  { name: 'sm',  value: '8px' },
  { name: 'md',  value: '16px' },
  { name: 'lg',  value: '24px' },
  { name: 'xl',  value: '32px' },
  { name: '2xl', value: '48px' },
  { name: '3xl', value: '64px' },
]

import { ref } from 'vue'
const text = ref('')

const selected = ref(null)
const options = ['Opción 1', 'Opción 2', 'Opción 3', 'Opción 4']
const check1 = ref(true)
const check2 = ref(false)
const check3 = ref(false)
const radio = ref('op1')
const toggle1 = ref(true)
const toggle2 = ref(false)
const toggle3 = ref(false)


import { useQuasar } from 'quasar'
const $q = useQuasar()

const notifySuccess = () => {
  $q.notify({ type: 'positive', message: 'Operación realizada con éxito.' })
}
const notifyError = () => {
  $q.notify({ type: 'negative', message: 'Ocurrió un error inesperado.' })
}
const notifyWarning = () => {
  $q.notify({ type: 'warning', message: 'Revisá los datos antes de continuar.' })
}
const notifyInfo = () => {
  $q.notify({ type: 'info', message: 'Información importante para el usuario.' })
}

const filter = ref('')
const tableSelected = ref([])

const tableColumns = [
  { name: 'id', label: 'ID', field: 'id', sortable: true, align: 'left' },
  { name: 'nombre', label: 'Nombre', field: 'nombre', sortable: true, align: 'left' },
  { name: 'destino', label: 'Destino', field: 'destino', sortable: true, align: 'left' },
  { name: 'precio', label: 'Precio', field: 'precio', sortable: true, align: 'right' },
  { name: 'estado', label: 'Estado', field: 'estado', align: 'center' },
]

const tableRows = [
  { id: 1, nombre: 'Juan García', destino: 'Caribe', precio: '$1.200', estado: 'Confirmado' },
  { id: 2, nombre: 'María López', destino: 'Mediterráneo', precio: '$2.400', estado: 'Pendiente' },
  { id: 3, nombre: 'Carlos Ruiz', destino: 'Alaska', precio: '$3.100', estado: 'Confirmado' },
  { id: 4, nombre: 'Ana Martínez', destino: 'Caribe', precio: '$1.800', estado: 'Cancelado' },
  { id: 5, nombre: 'Pedro Sánchez', destino: 'Europa', precio: '$2.900', estado: 'Pendiente' },
  { id: 6, nombre: 'Laura Torres', destino: 'Asia', precio: '$4.200', estado: 'Confirmado' },
  { id: 7, nombre: 'Diego Flores', destino: 'Mediterráneo', precio: '$2.100', estado: 'Pendiente' },
]


const dialogBasic = ref(false)
const dialogForm = ref(false)
const dialogConfirm = ref(false)


const activeTab = ref('vuelos')
const currentPage = ref(1)

</script>

<style lang="scss" scoped>
.ds-page {
  padding: 48px;
  max-width: 1200px;
  margin: 0 auto;
}

.ds-header {
  margin-bottom: 48px;

  h1 {
    font-size: 36px;
    font-weight: 700;
    color: $primary;
    margin: 0 0 8px;
  }

  p {
    font-size: 16px;
    color: $faded;
    margin: 0;
  }
}

.ds-section {
  margin-bottom: 64px;

  h2 {
    font-size: 20px;
    font-weight: 600;
    color: $dark;
    margin: 0 0 24px;
    padding-bottom: 8px;
    border-bottom: 2px solid $light;
  }
}

.ds-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
  gap: 16px;
}

.ds-token-card {
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid #e0e0e0;
}

.ds-color-swatch {
  height: 80px;
  width: 100%;
}

.ds-token-name {
  font-size: 12px;
  font-weight: 600;
  margin: 8px 8px 2px;
  color: $dark;
}

.ds-token-value {
  font-size: 11px;
  color: $faded;
  margin: 0 8px 8px;
}

.ds-type-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.ds-type-row {
  display: flex;
  align-items: baseline;
  gap: 24px;
}

.ds-token-meta {
  font-size: 11px;
  color: $faded;
  min-width: 140px;
}

.ds-spacing-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.ds-spacing-row {
  display: flex;
  align-items: center;
  gap: 24px;
}

.ds-spacing-bar {
  height: 8px;
  background: $primary;
  border-radius: 4px;
}

.ds-subsection {
  margin-bottom: 32px;

  h3 {
    font-size: 14px;
    font-weight: 600;
    color: $faded;
    margin: 0 0 16px;
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }
}

.ds-row {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  align-items: flex-start;
}

.q-btn--standard {
  box-shadow: none !important;
}

.ds-col {
  display: flex;
  flex-direction: column;
  gap: 16px;
  max-width: 480px;
}

.ds-card {
  width: 280px;
}

</style>