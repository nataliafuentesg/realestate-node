<script setup>
import { ref, onMounted } from 'vue'
import api from '../api/axios'
import { marcaproVet } from './marcaproVet'

const accounts = ref([])
const loading = ref(true)
const error = ref('')
const savingId = ref(null)
const savedId = ref(null)

const showForm = ref(false)
const editingId = ref(null)
const form = ref(emptyForm())
const formError = ref('')

function emptyForm() {
  return {
    businessName: '',
    accessToken: '',
    keywordsCsv: '',
    commentReplyMessage: '',
    dmMessage: '',
    active: true,
    answerMessages: false,
    aiInstructions: '',
  }
}

async function load() {
  loading.value = true
  error.value = ''
  try {
    const res = await api.get('/instagram-accounts')
    accounts.value = res.data
  } catch (err) {
    error.value = 'No se pudieron cargar las cuentas.'
  } finally {
    loading.value = false
  }
}

function openNew() {
  editingId.value = null
  form.value = emptyForm()
  showForm.value = true
}

function openEdit(account) {
  editingId.value = account.id
  form.value = {
    businessName: account.businessName,
    accessToken: '',
    keywordsCsv: account.keywordsCsv,
    commentReplyMessage: account.commentReplyMessage,
    dmMessage: account.dmMessage ?? '',
    active: account.active,
    answerMessages: account.answerMessages ?? false,
    aiInstructions: account.aiInstructions ?? '',
  }
  showForm.value = true
}

function formatDate(value) {
  return new Date(value).toLocaleDateString('es-CO', { day: 'numeric', month: 'long', year: 'numeric' })
}

function fillMarcaproVet() {
  form.value = { ...form.value, ...marcaproVet }
}

function closeForm() {
  formError.value = ''
  showForm.value = false
  editingId.value = null
}

async function save() {
  savingId.value = editingId.value ?? 'new'
  formError.value = ''
  try {
    const payload = { ...form.value, dmMessage: form.value.dmMessage || null }
    if (editingId.value) {
      await api.put(`/instagram-accounts/${editingId.value}`, payload)
    } else {
      await api.post('/instagram-accounts', payload)
    }
    await load()
    closeForm()
  } catch (err) {
    formError.value = err?.response?.data?.message || 'No se pudo guardar. Revisa los campos obligatorios.'
  } finally {
    savingId.value = null
  }
}

async function toggleActive(account) {
  savingId.value = account.id
  try {
    await api.put(`/instagram-accounts/${account.id}`, {
      businessName: account.businessName,
      accessToken: '',
      keywordsCsv: account.keywordsCsv,
      commentReplyMessage: account.commentReplyMessage,
      dmMessage: account.dmMessage,
      active: !account.active,
      answerMessages: account.answerMessages,
      aiInstructions: account.aiInstructions,
    })
    await load()
  } catch (err) {
    error.value = 'No se pudo cambiar el estado.'
  } finally {
    savingId.value = null
  }
}

async function remove(account) {
  if (!confirm(`¿Eliminar la cuenta de ${account.businessName}? Deja de responder comentarios de inmediato.`)) return
  savingId.value = account.id
  try {
    await api.delete(`/instagram-accounts/${account.id}`)
    await load()
  } catch (err) {
    error.value = 'No se pudo eliminar.'
  } finally {
    savingId.value = null
  }
}

onMounted(load)
</script>

<template>
  <div class="font-[family-name:var(--font-mp-body)]">
    <div class="flex items-center justify-between">
      <div>
        <h1 class="font-[family-name:var(--font-mp-heading)] text-2xl font-medium text-mp-fg">
          📸 Otros negocios en Instagram
        </h1>
        <p class="mt-1 max-w-xl text-sm text-mp-muted">
          Cuentas de Instagram de otros negocios de la agencia. Cuando alguien comenta una palabra
          clave, se responde el comentario (y opcionalmente un DM) de forma automática. La IA también puede contestar los mensajes privados.
        </p>
      </div>
      <button
        @click="openNew"
        class="shrink-0 rounded-full bg-mp-primary px-5 py-2 text-xs tracking-widest text-white hover:bg-mp-primary-hover"
      >
        + AGREGAR CUENTA
      </button>
    </div>

    <p v-if="error" class="mt-4 text-sm text-red-400">{{ error }}</p>
    <p v-if="loading" class="mt-10 text-mp-muted">Cargando…</p>

    <div v-else class="mt-8 space-y-3">
      <div
        v-for="account in accounts"
        :key="account.id"
        class="rounded-xl border border-mp-border/10 bg-mp-surface p-4"
      >
        <div class="flex flex-wrap items-start justify-between gap-3">
          <div class="min-w-0">
            <div class="flex items-center gap-2">
              <span class="font-medium text-mp-fg">{{ account.businessName }}</span>
              <span
                class="rounded-full px-2 py-0.5 text-[10px] tracking-wide"
                :class="account.active ? 'bg-green-500/15 text-green-400' : 'bg-mp-border/15 text-mp-muted'"
              >
                {{ account.active ? 'ACTIVA' : 'PAUSADA' }}
              </span>
              <span v-if="!account.hasToken" class="rounded-full bg-red-500/15 px-2 py-0.5 text-[10px] text-red-400">
                SIN TOKEN
              </span>
            </div>
            <p class="mt-1 text-xs text-mp-muted"><template v-if="account.username">@{{ account.username }}</template
              ><template v-else>ID de Instagram: {{ account.igUserId }}</template>
              <template v-if="account.tokenExpiresAt"> · Token hasta el {{ formatDate(account.tokenExpiresAt) }}, se renueva solo</template>
            </p>
            <p class="mt-1 text-xs text-mp-muted">
              {{ account.answerMessages ? 'La IA contesta los mensajes privados' : 'No contesta mensajes privados' }}
            </p>
            <p class="mt-2 text-sm text-mp-fg">
              <span class="text-mp-muted">Palabras clave: </span>{{ account.keywordsCsv }}
            </p>
            <p class="mt-1 text-sm text-mp-fg">
              <span class="text-mp-muted">Respuesta: </span>{{ account.commentReplyMessage }}
            </p>
            <p v-if="account.dmMessage" class="mt-1 text-sm text-mp-fg">
              <span class="text-mp-muted">DM: </span>{{ account.dmMessage }}
            </p>
          </div>

          <div class="flex shrink-0 items-center gap-3 text-sm">
            <button @click="openEdit(account)" class="text-mp-muted hover:text-mp-fg">Editar</button>
            <button
              @click="toggleActive(account)"
              :disabled="savingId === account.id"
              class="text-mp-muted hover:text-mp-fg disabled:opacity-50"
            >
              {{ account.active ? 'Pausar' : 'Activar' }}
            </button>
            <button
              @click="remove(account)"
              :disabled="savingId === account.id"
              class="text-mp-muted/70 hover:text-red-400 disabled:opacity-50"
            >
              Eliminar
            </button>
          </div>
        </div>
      </div>

      <p v-if="!accounts.length" class="text-mp-muted">Todavía no has conectado ninguna cuenta.</p>
    </div>

    <!-- Modal simple de crear/editar -->
    <div v-if="showForm" class="fixed inset-0 z-50 flex items-center justify-center bg-black/60 p-4">
      <div class="max-h-[90vh] w-full max-w-lg overflow-y-auto rounded-xl border border-mp-border/15 bg-mp-surface p-5">
        <h2 class="font-[family-name:var(--font-mp-heading)] text-lg font-medium text-mp-fg">
          {{ editingId ? 'Editar cuenta' : 'Nueva cuenta' }}
        </h2>
        <button type="button" @click="fillMarcaproVet" class="mt-1 text-xs text-mp-muted underline hover:text-mp-fg">
          Llenar con los textos de Marcapro Vet
        </button>

        <div class="mt-4 space-y-3">
          <div>
            <label class="mb-1 block text-xs text-mp-muted">Nombre del negocio</label>
            <input
              v-model="form.businessName"
              type="text"
              placeholder="Ej: Pintxo"
              class="w-full rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
            />
          </div>
          <div>
            <label class="mb-1 block text-xs text-mp-muted">
              Token de acceso {{ editingId ? '(déjalo vacío para no cambiarlo)' : '' }}
            </label>
            <input
              v-model="form.accessToken"
              type="password"
              placeholder="IGAA..."
              autocomplete="off"
              class="w-full rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
            />
            <p class="mt-1 text-[11px] text-mp-muted">Con el token se reconoce la cuenta y se activan sus avisos.</p>
          </div>
          <div>
            <label class="mb-1 block text-xs text-mp-muted">Palabras clave (separadas por coma)</label>
            <input
              v-model="form.keywordsCsv"
              type="text"
              placeholder="info, precio"
              class="w-full rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
            />
          </div>
          <div>
            <label class="mb-1 block text-xs text-mp-muted">Respuesta pública al comentario</label>
            <textarea
              v-model="form.commentReplyMessage"
              rows="2"
              class="w-full rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
            ></textarea>
          </div>
          <div>
            <label class="mb-1 block text-xs text-mp-muted">DM adicional (opcional)</label>
            <textarea
              v-model="form.dmMessage"
              rows="3"
              placeholder="Si lo dejas vacío, solo se responde el comentario."
              class="w-full rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
            ></textarea>
          </div>
          <label class="flex items-center gap-2 text-sm text-mp-fg">
            <input type="checkbox" v-model="form.answerMessages" class="accent-mp-primary" />
            La IA contesta los mensajes privados
          </label>
          <div v-if="form.answerMessages">
            <label for="ai-instructions" class="mb-1 block text-xs text-mp-muted">Lo que la IA puede contar del negocio</label>
            <textarea
              id="ai-instructions"
              v-model="form.aiInstructions"
              rows="10"
              placeholder="Qué hace el negocio, precios, horarios, enlaces y preguntas frecuentes. Lo que no esté aquí, la IA se lo pasa a una persona."
              class="w-full rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
            ></textarea>
          </div>
          <label class="flex items-center gap-2 text-sm text-mp-fg">
            <input type="checkbox" v-model="form.active" class="accent-mp-primary" />
            Activa
          </label>
        </div>

        <p v-if="formError" role="alert" class="mt-4 text-sm text-red-400">{{ formError }}</p>
        <div class="mt-5 flex items-center gap-3">
          <button
            @click="save"
            :disabled="savingId !== null"
            class="rounded-full bg-mp-primary px-5 py-1.5 text-xs tracking-widest text-white hover:bg-mp-primary-hover disabled:opacity-50"
          >
            {{ savingId !== null ? 'GUARDANDO…' : 'GUARDAR' }}
          </button>
          <button @click="closeForm" class="text-sm text-mp-muted hover:text-mp-fg">Cancelar</button>
        </div>
      </div>
    </div>
  </div>
</template>
