<script setup>
import { ref, computed, watch, onMounted } from 'vue'
import { useRouter, useRoute, RouterLink, RouterView } from 'vue-router'
import {
  LayoutDashboard,
  Building2,
  ClipboardList,
  CalendarDays,
  Users,
  MessageCircle,
  MessageSquare,
  Camera,
  Send,
  BarChart3,
  LogOut,
  Menu,
  X,
  Bell,
  BellOff,
  BellDot,
  ChevronsLeft,
  ChevronsRight,
  Wallet,
} from '@lucide/vue'
import { useAdminAuth } from './auth'
import { useUnreadCounts, countUnread } from './useUnreadCounts'
import { isPushSupported, getPushState, enablePush, disablePush, resyncPush, sendTestPush } from './push'

const router = useRouter()
const route = useRoute()
const { logout } = useAdminAuth()
const { whatsappConversations, instagramConversations, facebookConversations } = useUnreadCounts()

const waUnread = computed(() => countUnread(whatsappConversations.value))
const igUnread = computed(() => countUnread(instagramConversations.value))
const fbUnread = computed(() => countUnread(facebookConversations.value))

function handleLogout() {
  logout()
  router.push('/admin')
}

// Notificaciones push: "not-subscribed" | "subscribed" | "denied" | "unsupported"
const pushState = ref('not-subscribed')
const pushBusy = ref(false)
const pushError = ref('')

onMounted(async () => {
  if (!isPushSupported()) {
    pushState.value = 'unsupported'
    return
  }
  pushState.value = await getPushState()
  if (pushState.value === 'subscribed') resyncPush().catch(() => {})
})

async function testPush() {
  pushBusy.value = true
  pushError.value = ''
  try {
    const { devices, delivered } = await sendTestPush()
    pushError.value =
      devices === 0
        ? 'El servidor no tiene ningún dispositivo registrado. Toca "Notificaciones activas" para desactivar y vuelve a activarlas.'
        : delivered === 0
          ? `Se intentó enviar a ${devices} dispositivo(s) pero ninguno lo aceptó.`
          : `Enviada a ${delivered} de ${devices} dispositivo(s). Si no ves nada en este celular, revisa los permisos de notificaciones del teléfono.`
  } catch (err) {
    pushError.value = 'No se pudo enviar la prueba.'
  } finally {
    pushBusy.value = false
  }
}

async function togglePush() {
  pushBusy.value = true
  pushError.value = ''
  try {
    if (pushState.value === 'subscribed') {
      await disablePush()
      pushState.value = 'not-subscribed'
    } else {
      await enablePush()
      pushState.value = 'subscribed'
    }
  } catch (err) {
    pushState.value = await getPushState()
    pushError.value =
      pushState.value === 'denied'
        ? 'Bloqueaste las notificaciones para este sitio. Actívalas desde la configuración del navegador.'
        : 'No se pudo activar. Intenta de nuevo.'
  } finally {
    pushBusy.value = false
  }
}

const mobileMenuOpen = ref(false)
watch(() => route.fullPath, () => {
  mobileMenuOpen.value = false
})

// Colapsar a solo iconos para dar mas espacio a paneles como el de
// WhatsApp -- se recuerda entre sesiones.
const collapsed = ref(localStorage.getItem('mp-sidebar-collapsed') === '1')
watch(collapsed, (value) => {
  localStorage.setItem('mp-sidebar-collapsed', value ? '1' : '0')
})

const navGroups = computed(() => [
  {
    label: null,
    items: [
      { to: '/admin/panel', label: 'Panel', icon: LayoutDashboard },
      { to: '/admin/crm', label: 'CRM', icon: Users },
      { to: '/admin/cobros', label: 'Cobros', icon: Wallet },
    ],
  },
  {
    label: 'Inmobiliaria',
    items: [
      { to: '/admin/propiedades', label: 'Propiedades', icon: Building2 },
      { to: '/admin/leads', label: 'Leads', icon: ClipboardList },
      { to: '/admin/agenda', label: 'Agenda', icon: CalendarDays },
    ],
  },
  {
    label: 'Marketing',
    items: [
      { to: '/admin/whatsapp', label: 'WhatsApp', icon: MessageCircle, badge: waUnread.value },
      { to: '/admin/instagram', label: 'Instagram', icon: Camera },
      { to: '/admin/instagram/dms', label: 'IG DMs', icon: Send, badge: igUnread.value },
      { to: '/admin/facebook', label: 'Facebook', icon: MessageSquare },
      { to: '/admin/facebook/dms', label: 'FB DMs', icon: Send, badge: fbUnread.value },
      { to: '/admin/analytics', label: 'Analítica', icon: BarChart3 },
    ],
  },
])
</script>

<template>
  <div class="mp-dotgrid min-h-screen bg-mp-bg lg:flex">
    <!-- Barra superior movil -->
    <header class="flex items-center justify-between border-b border-mp-border/10 bg-mp-surface/60 px-4 py-3 backdrop-blur lg:hidden">
      <div class="flex items-center gap-2">
        <span class="flex h-7 w-7 shrink-0 items-center justify-center rounded-lg bg-mp-primary font-[family-name:var(--font-mp-heading)] text-xs font-bold text-white">
          M
        </span>
        <p class="font-[family-name:var(--font-mp-heading)] text-sm font-medium text-mp-fg">
          Marca<span class="text-mp-primary-hover">pro</span>
        </p>
      </div>
      <button
        @click="mobileMenuOpen = true"
        class="relative flex h-9 w-9 items-center justify-center rounded-lg text-mp-fg hover:bg-white/5"
      >
        <Menu :size="20" :stroke-width="1.75" />
        <span
          v-if="waUnread + igUnread + fbUnread > 0"
          class="absolute -right-0.5 -top-0.5 flex h-4 w-4 items-center justify-center rounded-full bg-mp-primary text-[9px] font-medium text-white"
        >
          {{ waUnread + igUnread + fbUnread }}
        </span>
      </button>
    </header>

    <!-- Fondo oscuro al abrir el menu en movil -->
    <div
      v-if="mobileMenuOpen"
      @click="mobileMenuOpen = false"
      class="fixed inset-0 z-40 bg-black/60 lg:hidden"
    ></div>

    <aside
      class="fixed inset-y-0 left-0 z-50 flex w-72 -translate-x-full flex-col justify-between border-r border-mp-border/10 bg-mp-surface px-5 py-8 transition-[transform,width] duration-200 lg:static lg:z-auto lg:shrink-0 lg:translate-x-0 lg:bg-mp-surface/60 lg:backdrop-blur"
      :class="[mobileMenuOpen ? 'translate-x-0' : '', collapsed ? 'lg:w-20 lg:px-3' : 'lg:w-64']"
    >
      <div>
        <div class="flex items-center justify-between px-1" :class="collapsed ? 'lg:justify-center lg:px-0' : ''">
          <div class="flex items-center gap-2.5">
            <span
              class="flex h-8 w-8 shrink-0 items-center justify-center rounded-lg bg-mp-primary font-[family-name:var(--font-mp-heading)] text-sm font-bold text-white"
            >
              M
            </span>
            <div v-if="!collapsed" class="lg:block">
              <p class="font-[family-name:var(--font-mp-heading)] text-base font-medium leading-tight text-mp-fg">
                Marca<span class="text-mp-primary-hover">pro</span>
              </p>
              <p class="font-[family-name:var(--font-mp-body)] text-[10px] tracking-widest text-mp-muted">
                VENTAS SABANA · ADMIN
              </p>
            </div>
          </div>
          <button
            @click="mobileMenuOpen = false"
            class="flex h-8 w-8 items-center justify-center rounded-lg text-mp-muted hover:bg-white/5 hover:text-mp-fg lg:hidden"
          >
            <X :size="18" :stroke-width="1.75" />
          </button>
        </div>

        <nav class="mt-10 flex flex-col gap-5 font-[family-name:var(--font-mp-body)] text-sm">
          <div v-for="(group, i) in navGroups" :key="i">
            <p
              v-if="group.label && !collapsed"
              class="mb-1.5 px-4 text-[10px] font-medium tracking-widest text-mp-muted/60"
            >
              {{ group.label.toUpperCase() }}
            </p>
            <div class="flex flex-col gap-0.5">
              <RouterLink
                v-for="item in group.items"
                :key="item.to"
                :to="item.to"
                :title="collapsed ? item.label : null"
                class="relative flex items-center gap-2.5 rounded-lg px-4 py-2.5 text-mp-muted transition-colors hover:bg-white/5 hover:text-mp-fg"
                :class="collapsed ? 'lg:justify-center lg:px-0' : ''"
                active-class="!bg-mp-primary/15 !text-mp-primary-hover"
              >
                <component :is="item.icon" :size="16" :stroke-width="1.75" class="shrink-0" />
                <span v-if="!collapsed" class="flex-1">{{ item.label }}</span>
                <span
                  v-if="item.badge && !collapsed"
                  class="flex h-5 min-w-5 items-center justify-center rounded-full bg-mp-primary px-1.5 text-[10px] font-medium text-white"
                >
                  {{ item.badge }}
                </span>
                <span
                  v-else-if="item.badge && collapsed"
                  class="absolute right-1 top-1.5 h-2 w-2 rounded-full bg-mp-primary lg:block hidden"
                ></span>
              </RouterLink>
            </div>
          </div>
        </nav>
      </div>

      <div class="flex flex-col gap-2 font-[family-name:var(--font-mp-body)]">
        <button
          v-if="pushState !== 'unsupported'"
          @click="togglePush"
          :disabled="pushBusy || pushState === 'denied'"
          :title="collapsed ? 'Notificaciones' : null"
          class="flex items-center gap-2.5 rounded-lg px-4 py-2.5 text-left text-sm transition-colors hover:bg-white/5 disabled:opacity-50"
          :class="[pushState === 'subscribed' ? 'text-mp-primary-hover' : 'text-mp-muted hover:text-mp-fg', collapsed ? 'lg:justify-center lg:px-0' : '']"
        >
          <BellDot v-if="pushState === 'subscribed'" :size="16" :stroke-width="1.75" />
          <BellOff v-else-if="pushState === 'denied'" :size="16" :stroke-width="1.75" />
          <Bell v-else :size="16" :stroke-width="1.75" />
          <span v-if="!collapsed" class="flex-1">
            {{
              pushState === 'subscribed'
                ? 'Notificaciones activas'
                : pushState === 'denied'
                  ? 'Notificaciones bloqueadas'
                  : pushBusy
                    ? 'Activando...'
                    : 'Activar notificaciones'
            }}
          </span>
        </button>
        <button
          v-if="pushState === 'subscribed' && !collapsed"
          @click="testPush"
          :disabled="pushBusy"
          class="px-4 pb-1 text-left text-xs text-mp-primary-hover hover:underline disabled:opacity-50"
        >
          Enviar notificación de prueba
        </button>
        <p v-if="pushError && !collapsed" class="px-4 text-xs text-red-400">{{ pushError }}</p>

        <button
          @click="handleLogout"
          :title="collapsed ? 'Cerrar sesión' : null"
          class="flex items-center gap-2.5 rounded-lg px-4 py-2.5 text-left text-sm text-mp-muted transition-colors hover:bg-white/5 hover:text-mp-fg"
          :class="collapsed ? 'lg:justify-center lg:px-0' : ''"
        >
          <LogOut :size="16" :stroke-width="1.75" />
          <span v-if="!collapsed">Cerrar sesión</span>
        </button>

        <button
          @click="collapsed = !collapsed"
          class="hidden items-center justify-center gap-2 rounded-lg px-4 py-2 text-xs text-mp-muted/60 transition-colors hover:bg-white/5 hover:text-mp-fg lg:flex"
        >
          <ChevronsRight v-if="collapsed" :size="15" :stroke-width="1.75" />
          <template v-else>
            <ChevronsLeft :size="15" :stroke-width="1.75" />
            <span>Colapsar</span>
          </template>
        </button>
      </div>
    </aside>

    <main class="min-w-0 flex-1 p-4 sm:p-6 lg:p-10">
      <RouterView />
    </main>
  </div>
</template>
