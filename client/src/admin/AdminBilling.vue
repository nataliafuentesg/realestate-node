<script setup>
import { ref, onMounted, computed } from 'vue'
import api from '../api/axios'

const clients = ref([])
const loading = ref(true)
const error = ref('')
const saving = ref(false)
const saveError = ref('')
const deletingId = ref(null)
const busyId = ref(null)
const notice = ref('')

const emptyForm = () => ({
  name: '',
  whatsappNumber: '',
  amount: null,
  currency: 'COP',
  paymentLink: '',
  paymentInfo: '',
  payerEmail: '',
  concept: '',
  billingDaysOfMonth: '',
  checkInDaysAfterDue: 3,
  pendingCycles: 0,
  active: true,
})

const form = ref(emptyForm())
const editingId = ref(null)
const showForm = ref(false)

function formatAmount(amount, currency) {
  if (currency === 'USD') {
    return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(amount)
  }
  return new Intl.NumberFormat('es-CO', { style: 'currency', currency: 'COP', maximumFractionDigits: 0 }).format(amount)
}

async function loadClients() {
  loading.value = true
  error.value = ''
  try {
    const res = await api.get('/billing/clients')
    clients.value = res.data
  } catch (err) {
    error.value = 'No se pudieron cargar los clientes de cobro.'
  } finally {
    loading.value = false
  }
}

function openNewForm() {
  editingId.value = null
  form.value = emptyForm()
  saveError.value = ''
  showForm.value = true
}

function openEditForm(client) {
  editingId.value = client.id
  form.value = {
    name: client.name,
    whatsappNumber: client.whatsappNumber,
    amount: client.amount,
    currency: client.currency,
    paymentLink: client.paymentLink,
    paymentInfo: client.paymentInfo || '',
    payerEmail: client.payerEmail || '',
    concept: client.concept,
    billingDaysOfMonth: (client.billingDaysOfMonth || []).join(', '),
    checkInDaysAfterDue: client.checkInDaysAfterDue,
    pendingCycles: client.pendingCycles || 0,
    active: client.active,
  }
  saveError.value = ''
  showForm.value = true
}

function closeForm() {
  showForm.value = false
  editingId.value = null
}

async function submitForm() {
  saving.value = true
  saveError.value = ''
  try {
    const days = form.value.billingDaysOfMonth
      .split(',')
      .map((d) => parseInt(d.trim(), 10))
      .filter((d) => !isNaN(d) && d >= 1 && d <= 31)

    if (days.length === 0) {
      saveError.value = 'Ingresa al menos un día de cobro válido (1-31).'
      saving.value = false
      return
    }

    if (!form.value.paymentLink.trim() && !form.value.paymentInfo.trim()) {
      saveError.value = 'Escribe la cuenta o llave, el link de pago, o ambos.'
      saving.value = false
      return
    }

    const payload = { ...form.value, billingDaysOfMonth: days }
    // Solo se manda si lo cambiaste, para no pisar un cobro que se sumó mientras editabas.
    const before = editingId.value ? clients.value.find((c) => c.id === editingId.value)?.pendingCycles || 0 : 0
    if (payload.pendingCycles === before || payload.pendingCycles === '') delete payload.pendingCycles

    if (editingId.value) {
      await api.put(`/billing/clients/${editingId.value}`, payload)
    } else {
      await api.post('/billing/clients', payload)
    }
    closeForm()
    await loadClients()
  } catch (err) {
    saveError.value = 'No se pudo guardar. Revisa los campos.'
  } finally {
    saving.value = false
  }
}

async function handleDelete(client) {
  if (!confirm(`¿Eliminar "${client.name}" de los cobros recurrentes? Esto no se puede deshacer.`)) return
  deletingId.value = client.id
  try {
    await api.delete(`/billing/clients/${client.id}`)
    clients.value = clients.value.filter((c) => c.id !== client.id)
  } catch (err) {
    alert('No se pudo eliminar.')
  } finally {
    deletingId.value = null
  }
}

function formatDate(value) {
  if (!value) return '—'
  return new Date(`${value}T00:00:00`).toLocaleDateString('es-CO', { day: 'numeric', month: 'short', year: 'numeric' })
}

// Total vencido, separado por moneda (no se suman pesos con dólares).
const totals = computed(() => {
  const sums = {}
  for (const c of clients.value) {
    if (c.amountDue > 0) sums[c.currency] = (sums[c.currency] || 0) + c.amountDue
  }
  return Object.entries(sums).map(([currency, total]) => `${formatAmount(total, currency)} ${currency}`)
})

async function sendReminder(client) {
  const due = client.amountDue > 0 ? client.amountDue : client.amount
  const channels = client.payerEmail ? 'WhatsApp y correo' : 'WhatsApp (no tiene correo guardado)'
  if (!confirm(`¿Enviar ahora a "${client.name}" el recordatorio por ${formatAmount(due, client.currency)}? Sale por ${channels}.`)) return
  busyId.value = client.id
  notice.value = ''
  try {
    const { data } = await api.post(`/billing/clients/${client.id}/remind`)
    const parts = [data.whatsapp ? 'WhatsApp enviado' : 'WhatsApp NO se pudo enviar']
    if (data.email !== null) parts.push(data.email ? 'correo enviado' : 'correo NO se pudo enviar')
    notice.value = `${client.name}: ${parts.join(' · ')}`
    await loadClients()
  } catch (err) {
    notice.value = 'No se pudo enviar el recordatorio.'
  } finally {
    busyId.value = null
  }
}

async function markPaid(client) {
  if (!confirm(`¿Marcar como pagado todo lo de "${client.name}" (${formatAmount(client.amountDue, client.currency)})?`)) return
  busyId.value = client.id
  notice.value = ''
  try {
    await api.post(`/billing/clients/${client.id}/paid`)
    await loadClients()
  } catch (err) {
    notice.value = 'No se pudo marcar como pagado.'
  } finally {
    busyId.value = null
  }
}

const formTitle = computed(() => (editingId.value ? 'Editar cliente' : 'Nuevo cliente de cobro'))

onMounted(loadClients)
</script>

<template>
  <div class="font-[family-name:var(--font-mp-body)]">
    <div class="flex items-center justify-between">
      <h1 class="font-[family-name:var(--font-mp-heading)] text-2xl font-medium text-mp-fg">💰 Cobros recurrentes</h1>
      <button
        @click="openNewForm"
        class="rounded-full bg-mp-primary px-6 py-2.5 text-xs tracking-widest text-white transition-colors hover:bg-mp-primary-hover"
      >
        + NUEVO CLIENTE
      </button>
    </div>

    <p class="mt-2 text-sm text-mp-muted/70">
      Cada día de cobro, a las 9:00 a. m., el cliente recibe por WhatsApp y correo cuánto debe, la fecha y cómo pagar.
      Si pasan los días configurados sin marcarlo como pagado, te llega una notificación.
    </p>
    <p v-if="totals.length" class="mt-4 text-sm text-amber-400">Pendiente por cobrar: {{ totals.join(' + ') }}</p>
    <p v-if="notice" class="mt-4 text-sm text-mp-fg">{{ notice }}</p>

    <p v-if="loading" class="mt-10 text-mp-muted">Cargando...</p>
    <p v-else-if="error" class="mt-10 text-red-400">{{ error }}</p>
    <p v-else-if="clients.length === 0" class="mt-10 text-mp-muted">
      Todavía no hay clientes de cobro. Crea el primero.
    </p>

    <div v-else class="mt-8 overflow-x-auto rounded-xl border border-mp-border/10 bg-mp-surface">
      <table class="w-full text-left text-sm">
        <thead>
          <tr class="border-b border-mp-border/10 text-xs tracking-widest text-mp-muted/60">
            <th class="px-5 py-3 font-normal">CLIENTE</th>
            <th class="px-5 py-3 font-normal">VALOR</th>
            <th class="px-5 py-3 font-normal">PRÓXIMO COBRO</th>
            <th class="px-5 py-3 font-normal">DEBE</th>
            <th class="px-5 py-3 font-normal"></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="client in clients" :key="client.id" class="border-b border-mp-border/5 last:border-0">
            <td class="px-5 py-3">
              <span class="text-mp-fg">{{ client.name }}</span>
              <span class="block text-xs text-mp-muted/60">{{ client.whatsappNumber }}</span>
              <span class="block text-xs" :class="client.payerEmail ? 'text-mp-muted/60' : 'text-amber-400'">
                {{ client.payerEmail || 'Sin correo' }}
              </span>
              <span v-if="!client.active" class="text-xs text-amber-400">Inactivo</span>
            </td>
            <td class="px-5 py-3 text-mp-muted whitespace-nowrap">
              {{ formatAmount(client.amount, client.currency) }} {{ client.currency }}
              <span class="block text-xs text-mp-muted/60">día {{ (client.billingDaysOfMonth || []).join(' y ') }}</span>
            </td>
            <td class="px-5 py-3 text-mp-muted whitespace-nowrap">{{ client.active ? formatDate(client.nextDueDate) : '—' }}</td>
            <td class="px-5 py-3 whitespace-nowrap">
              <template v-if="client.amountDue > 0">
                <span class="text-amber-400">{{ formatAmount(client.amountDue, client.currency) }} {{ client.currency }}</span>
                <span class="block text-xs text-mp-muted/60">
                  {{ client.pendingCycles === 1 ? '1 pago' : `${client.pendingCycles} pagos` }} · último corte {{ formatDate(client.lastReminderSentDate) }}
                </span>
              </template>
              <span v-else class="text-xs text-green-400">Al día</span>
            </td>
            <td class="px-5 py-3 whitespace-nowrap">
              <div class="flex flex-col items-end gap-1.5">
              <button
                @click="sendReminder(client)"
                :disabled="busyId === client.id"
                class="text-mp-primary-hover hover:underline disabled:opacity-50"
              >
                Enviar recordatorio
              </button>
              <button
                v-if="client.amountDue > 0"
                @click="markPaid(client)"
                :disabled="busyId === client.id"
                class="text-green-400 hover:underline disabled:opacity-50"
              >
                Marcar pagado
              </button>
              <button @click="openEditForm(client)" class="text-mp-primary-hover hover:underline">Editar</button>
              <button
                @click="handleDelete(client)"
                :disabled="deletingId === client.id"
                class="text-red-400 hover:underline disabled:opacity-50"
              >
                {{ deletingId === client.id ? 'Eliminando...' : 'Eliminar' }}
              </button>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Modal de crear/editar -->
    <div v-if="showForm" class="fixed inset-0 z-50 flex items-center justify-center bg-black/60 p-4" @click.self="closeForm">
      <div class="max-h-full w-full max-w-lg overflow-y-auto overscroll-contain rounded-xl border border-mp-border/10 bg-mp-surface p-6">
        <h2 class="font-[family-name:var(--font-mp-heading)] text-lg font-medium text-mp-fg">{{ formTitle }}</h2>

        <form @submit.prevent="submitForm" class="mt-5 space-y-4">
          <div>
            <label class="mb-1 block text-xs tracking-widest text-mp-muted">NOMBRE</label>
            <input
              v-model="form.name"
              required
              placeholder="Ej. Pintxo Pincho"
              class="w-full rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
            />
          </div>

          <div>
            <label class="mb-1 block text-xs tracking-widest text-mp-muted">WHATSAPP DEL CLIENTE (con indicativo, solo números)</label>
            <input
              v-model="form.whatsappNumber"
              required
              placeholder="573001234567"
              class="w-full rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
            />
          </div>

          <div>
            <label class="mb-1 block text-xs tracking-widest text-mp-muted">CORREO DEL CLIENTE</label>
            <input
              v-model="form.payerEmail"
              type="email"
              placeholder="cliente@correo.com"
              class="w-full rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
            />
          </div>

          <div class="grid grid-cols-2 gap-4">
            <div>
              <label class="mb-1 block text-xs tracking-widest text-mp-muted">MONTO</label>
              <input
                v-model.number="form.amount"
                type="number"
                min="0"
                required
                class="w-full rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
              />
            </div>
            <div>
              <label class="mb-1 block text-xs tracking-widest text-mp-muted">MONEDA</label>
              <select
                v-model="form.currency"
                class="w-full rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
              >
                <option value="COP">COP</option>
                <option value="USD">USD</option>
              </select>
            </div>
          </div>

          <div>
            <label class="mb-1 block text-xs tracking-widest text-mp-muted">
              CONCEPTO (ej. "Mantenimiento web" — el mes se agrega solo cada vez que se manda)
            </label>
            <input
              v-model="form.concept"
              required
              placeholder="Mantenimiento web"
              class="w-full rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
            />
          </div>

          <div>
            <label class="mb-1 block text-xs tracking-widest text-mp-muted">CUENTA O LLAVE (así la verá el cliente)</label>
            <input
              v-model="form.paymentInfo"
              maxlength="200"
              placeholder="Ej. Llave 3001234567 a nombre de ..."
              class="w-full rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
            />
          </div>

          <div>
            <label class="mb-1 block text-xs tracking-widest text-mp-muted">LINK DE PAGO (opcional si hay cuenta o llave)</label>
            <input
              v-model="form.paymentLink"
              placeholder="https://checkout.bold.co/..."
              class="w-full rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
            />
          </div>

          <div>
            <label class="mb-1 block text-xs tracking-widest text-mp-muted">
              DÍAS DE COBRO EN EL MES (separados por coma, ej. "15" o "1, 15")
            </label>
            <input
              v-model="form.billingDaysOfMonth"
              required
              placeholder="15"
              class="w-full rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
            />
          </div>

          <div>
            <label class="mb-1 block text-xs tracking-widest text-mp-muted">
              AVISARTE SI NO HA PAGADO, A LOS CUÁNTOS DÍAS
            </label>
            <input
              v-model.number="form.checkInDaysAfterDue"
              type="number"
              min="1"
              required
              class="w-full rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
            />
          </div>

          <div>
            <label class="mb-1 block text-xs tracking-widest text-mp-muted">
              PAGOS ATRASADOS (cortes que ya pasaron sin pagar; 0 si está al día)
            </label>
            <input
              v-model.number="form.pendingCycles"
              type="number"
              min="0"
              max="36"
              class="w-full rounded-lg border border-mp-border/15 bg-mp-bg px-3 py-2 text-sm text-mp-fg focus:border-mp-primary focus:outline-none"
            />
          </div>

          <label class="flex items-center gap-2 text-sm text-mp-fg">
            <input v-model="form.active" type="checkbox" class="rounded border-mp-border/30" />
            Activo (si lo desactivas, no se le manda nada)
          </label>

          <p v-if="saveError" class="text-sm text-red-400">{{ saveError }}</p>

          <div class="flex items-center justify-end gap-3 pt-2">
            <button type="button" @click="closeForm" class="text-sm text-mp-muted hover:text-mp-fg">Cancelar</button>
            <button
              type="submit"
              :disabled="saving"
              class="rounded-full bg-mp-primary px-6 py-2.5 text-xs tracking-widest text-white transition-colors hover:bg-mp-primary-hover disabled:opacity-50"
            >
              {{ saving ? 'GUARDANDO...' : 'GUARDAR' }}
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>
