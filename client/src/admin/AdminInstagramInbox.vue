<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick, computed } from 'vue'
import { ArrowLeft, Bot, UserRound } from '@lucide/vue'
import { useRoute } from 'vue-router'
import api from '../api/axios'
import ConversationSummary from './ConversationSummary.vue'
import ConnectedAccountBadge from './ConnectedAccountBadge.vue'

const conversations = ref([])
const loadingConversations = ref(true)
const selectedSenderId = ref(null)
const messages = ref([])
const loadingThread = ref(false)
const replyText = ref('')
const sending = ref(false)
const error = ref('')

const threadRef = ref(null)
let pollTimer = null

function formatTime(value) {
  return new Date(value).toLocaleString('es-CO', { dateStyle: 'short', timeStyle: 'short' })
}

function isUnread(c) {
  return c.lastDirection === 'INBOUND'
}

const accountFilter = ref('')
const accountOf = (c) => c.accountName ?? 'Marcapro'
const accounts = computed(() => [...new Set(conversations.value.map(accountOf))].sort())
const visibleConversations = computed(() =>
  conversations.value.filter((c) => !accountFilter.value || accountOf(c) === accountFilter.value),
)

const selectedConversation = computed(() => conversations.value.find((c) => c.senderId === selectedSenderId.value))

async function loadConversations() {
  try {
    const res = await api.get('/instagram/conversations')
    conversations.value = res.data
  } catch (err) {
    error.value = 'No se pudieron cargar las conversaciones.'
  } finally {
    loadingConversations.value = false
  }
}

async function selectConversation(senderId) {
  selectedSenderId.value = senderId
  loadingThread.value = true
  try {
    const res = await api.get(`/instagram/conversations/${senderId}`)
    messages.value = res.data
    await nextTick()
    scrollToBottom()
  } catch (err) {
    error.value = 'No se pudo cargar la conversación.'
  } finally {
    loadingThread.value = false
  }
}

function scrollToBottom() {
  if (threadRef.value) threadRef.value.scrollTop = threadRef.value.scrollHeight
}

const takeoverBusy = ref(false)

// Quien lleva la conversacion: la IA (por defecto) o una persona. Al responder a mano
// la IA se calla sola; este boton la devuelve (o toma el control sin escribir).
async function toggleTakeover() {
  const conversation = selectedConversation.value
  if (!conversation) return
  takeoverBusy.value = true
  try {
    if (conversation.humanHandling) {
      await api.delete(`/instagram/conversations/${selectedSenderId.value}/takeover`)
    } else {
      await api.put(`/instagram/conversations/${selectedSenderId.value}/takeover`)
    }
    conversation.humanHandling = !conversation.humanHandling
  } catch (err) {
    error.value = 'No se pudo cambiar quién lleva la conversación.'
  } finally {
    takeoverBusy.value = false
  }
}

async function sendReply() {
  if (!replyText.value.trim() || !selectedSenderId.value) return
  sending.value = true
  try {
    await api.post(`/instagram/conversations/${selectedSenderId.value}/reply`, { body: replyText.value })
    replyText.value = ''
    error.value = ''
    await selectConversation(selectedSenderId.value)
    await loadConversations()
  } catch (err) {
    error.value = err?.response?.data?.message || 'No se pudo enviar el mensaje.'
  } finally {
    sending.value = false
  }
}

const route = useRoute()

onMounted(() => {
  loadConversations()
  // Enlace desde el CRM: ?c=<id> abre esa conversacion.
  if (route.query.c) selectConversation(String(route.query.c))
  // Refresco simple por polling -- no hay websocket, pero alcanza para que
  // no toque recargar la pagina para ver mensajes nuevos.
  pollTimer = setInterval(() => {
    loadConversations()
    if (selectedSenderId.value) selectConversation(selectedSenderId.value)
  }, 8000)
})

onBeforeUnmount(() => {
  if (pollTimer) clearInterval(pollTimer)
})
</script>

<template>
  <div class="flex h-[calc(100vh-6.5rem)] flex-col font-[family-name:var(--font-mp-body)] lg:h-[calc(100vh-6rem)]">
    <ConnectedAccountBadge platform="instagram" />
    <h1 class="font-[family-name:var(--font-mp-heading)] text-2xl font-medium text-mp-fg">📸 Instagram DMs</h1>
    <select
      v-if="accounts.length > 1"
      v-model="accountFilter"
      aria-label="Cuenta de Instagram"
      class="mt-3 self-start rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
    >
      <option value="">Todas las cuentas</option>
      <option v-for="a in accounts" :key="a" :value="a">{{ a }}</option>
    </select>
    <p v-if="error" class="mt-2 text-sm text-red-400">{{ error }}</p>

    <div class="mt-4 flex min-h-0 flex-1 gap-6 lg:mt-6">
      <!-- Lista de conversaciones: en movil ocupa toda la pantalla y se oculta al abrir un chat -->
      <div
        class="w-full shrink-0 overflow-y-auto rounded-xl border border-mp-border/10 bg-mp-surface lg:block lg:max-w-xs"
        :class="selectedSenderId ? 'hidden' : 'block'"
      >
        <p v-if="loadingConversations" class="p-5 text-sm text-mp-muted">Cargando...</p>
        <p v-else-if="visibleConversations.length === 0" class="p-5 text-sm text-mp-muted">
          Todavía no hay conversaciones.
        </p>
        <button
          v-for="c in visibleConversations"
          :key="c.senderId"
          @click="selectConversation(c.senderId)"
          class="flex w-full items-start gap-2 border-b border-mp-border/5 px-4 py-3 text-left transition-colors last:border-0 hover:bg-white/5"
          :class="selectedSenderId === c.senderId ? 'bg-mp-primary/10' : ''"
        >
          <span
            class="mt-1.5 h-2 w-2 shrink-0 rounded-full"
            :class="isUnread(c) ? 'bg-mp-primary' : 'bg-transparent'"
          ></span>
          <span class="min-w-0 flex-1">
            <p class="truncate text-sm" :class="isUnread(c) ? 'font-semibold text-mp-fg' : 'font-medium text-mp-fg'">
              Usuario {{ c.senderId.slice(-6) }}
            </p>
            <p class="mt-1 truncate text-xs" :class="isUnread(c) ? 'text-mp-fg/80' : 'text-mp-muted'">
              {{ c.lastDirection === 'OUTBOUND' ? 'Tú: ' : '' }}{{ c.lastMessage }}
            </p>
            <p class="mt-1 text-[10px] text-mp-muted/50"><template v-if="accounts.length > 1">{{ accountOf(c) }} · </template>{{ formatTime(c.lastMessageAt) }}</p>
          </span>
        </button>
      </div>

      <!-- Hilo del chat: en movil ocupa toda la pantalla solo cuando hay uno seleccionado -->
      <div
        class="min-w-0 flex-1 flex-col rounded-xl border border-mp-border/10 bg-mp-surface lg:flex"
        :class="selectedSenderId ? 'flex' : 'hidden'"
      >
        <template v-if="selectedSenderId">
          <div class="flex items-center gap-2 border-b border-mp-border/10 px-3 py-3 lg:px-5">
            <button
              @click="selectedSenderId = null"
              class="flex h-8 w-8 shrink-0 items-center justify-center rounded-lg text-mp-muted hover:bg-white/5 hover:text-mp-fg lg:hidden"
            >
              <ArrowLeft :size="18" :stroke-width="1.75" />
            </button>
            <p class="min-w-0 flex-1 text-sm font-medium text-mp-fg">Usuario {{ selectedSenderId.slice(-6) }}<span v-if="selectedConversation && accounts.length > 1" class="ml-2 text-xs font-normal text-mp-muted">{{ accountOf(selectedConversation) }}</span></p>
            <button
              type="button"
              @click="toggleTakeover"
              :disabled="takeoverBusy"
              class="flex shrink-0 items-center gap-1.5 rounded-full border px-3 py-1.5 text-xs font-medium transition-colors disabled:opacity-50"
              :class="
                selectedConversation?.humanHandling
                  ? 'border-mp-primary/40 bg-mp-primary/15 text-mp-primary-hover'
                  : 'border-mp-border/15 bg-mp-bg text-mp-muted hover:text-mp-fg'
              "
              :title="selectedConversation?.humanHandling ? 'La IA está en silencio, tú respondes' : 'La IA puede responder sola'"
            >
              <UserRound v-if="selectedConversation?.humanHandling" :size="13" :stroke-width="2" />
              <Bot v-else :size="13" :stroke-width="2" />
              <span class="hidden sm:inline">{{ selectedConversation?.humanHandling ? 'Tú al mando' : 'IA activa' }}</span>
            </button>
          </div>

          <ConversationSummary
            :key="selectedSenderId"
            channel="instagram"
            :conversation-id="selectedSenderId"
            :version="messages.length ? messages[messages.length - 1].id : 0"
          />

          <div ref="threadRef" class="flex-1 space-y-3 overflow-y-auto p-4 lg:p-5">
            <p v-if="loadingThread" class="text-sm text-mp-muted">Cargando...</p>
            <div
              v-for="m in messages"
              :key="m.id"
              class="flex"
              :class="m.direction === 'OUTBOUND' ? 'justify-end' : 'justify-start'"
            >
              <div
                class="max-w-[85%] whitespace-pre-wrap rounded-2xl px-4 py-2.5 text-sm sm:max-w-[75%]"
                :class="
                  m.direction === 'OUTBOUND'
                    ? 'rounded-br-sm bg-mp-primary text-white'
                    : 'rounded-bl-sm bg-white/5 text-mp-fg'
                "
              >
                {{ m.body }}
                <p
                  class="mt-1 text-[10px]"
                  :class="m.direction === 'OUTBOUND' ? 'text-white/70' : 'text-mp-muted'"
                >
                  {{ formatTime(m.createdAt) }}
                </p>
              </div>
            </div>
          </div>

          <form @submit.prevent="sendReply" class="flex gap-2 border-t border-mp-border/10 p-3 lg:p-4">
            <input
              v-model="replyText"
              type="text"
              placeholder="Escribe una respuesta..."
              class="flex-1 rounded-full border border-mp-border/15 bg-mp-bg px-4 py-2.5 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
            />
            <button
              type="submit"
              :disabled="sending || !replyText.trim()"
              class="rounded-full bg-mp-primary px-6 py-2.5 text-xs tracking-widest text-white hover:bg-mp-primary-hover disabled:opacity-50"
            >
              {{ sending ? '...' : 'ENVIAR' }}
            </button>
          </form>
          <p class="px-4 pb-3 text-[11px] text-mp-muted/60">
            Solo puedes escribir texto libre si el cliente escribió en las últimas 24h. Fuera de ese plazo, la API lo
            rechaza.
          </p>
        </template>

        <div v-else class="hidden flex-1 items-center justify-center lg:flex">
          <p class="text-sm text-mp-muted/60">Selecciona una conversación</p>
        </div>
      </div>
    </div>
  </div>
</template>
