<template>
  <div ref="root" class="relative inline-block" :class="block ? 'w-full' : ''">
    <button
      type="button"
      :class="[buttonClass, block ? 'w-full' : '']"
      :aria-expanded="open"
      aria-haspopup="menu"
      @click="open = !open"
    >
      <svg v-if="icon" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" /></svg>
      <slot>Send an email</slot>
      <svg class="h-3.5 w-3.5 opacity-80 transition-transform" :class="{ 'rotate-180': open }" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M19 9l-7 7-7-7" /></svg>
    </button>

    <Transition
      enter-active-class="transition duration-150 ease-out"
      enter-from-class="opacity-0 scale-95"
      enter-to-class="opacity-100 scale-100"
      leave-active-class="transition duration-100 ease-in"
      leave-from-class="opacity-100 scale-100"
      leave-to-class="opacity-0 scale-95"
    >
      <div
        v-if="open"
        role="menu"
        class="absolute z-50 w-60 rounded-2xl border border-gray-700 bg-gray-900/95 p-1.5 shadow-2xl backdrop-blur-md"
        :class="[
          up ? 'bottom-full mb-2 origin-bottom' : 'top-full mt-2 origin-top',
          align === 'right' ? 'right-0' : 'left-0',
        ]"
      >
        <p class="px-3 pt-2 pb-1 text-[11px] font-medium uppercase tracking-wider text-gray-500">Email me with</p>
        <a
          v-for="opt in options"
          :key="opt.label"
          :href="opt.href"
          :target="opt.external ? '_blank' : undefined"
          :rel="opt.external ? 'noopener noreferrer' : undefined"
          role="menuitem"
          class="flex items-center gap-3 rounded-xl px-3 py-2.5 text-sm font-medium text-gray-200 transition hover:bg-gray-800 hover:text-white focus:outline-none focus-visible:bg-gray-800"
          @click="open = false"
        >
          <span class="flex h-7 w-7 items-center justify-center rounded-lg text-[11px] font-bold" :class="opt.badge">{{ opt.short }}</span>
          {{ opt.label }}
        </a>
        <p class="px-3 pt-1 pb-2 text-xs text-gray-500 break-all">{{ email }}</p>
      </div>
    </Transition>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  subject: { type: String, default: 'Project enquiry' },
  buttonClass: { type: String, default: 'btn-primary' },
  align: { type: String, default: 'left' },
  up: { type: Boolean, default: false },
  block: { type: Boolean, default: false },
  icon: { type: Boolean, default: true },
})

const email = 'hello@jefferastus.co.ke'
const open = ref(false)
const root = ref(null)

const s = encodeURIComponent(props.subject)
const body = encodeURIComponent('Hi Geoffrey,\n\n')

const options = [
  {
    label: 'Gmail',
    short: 'G',
    badge: 'bg-red-500/15 text-red-400',
    href: `https://mail.google.com/mail/?view=cm&fs=1&to=${email}&su=${s}&body=${body}`,
    external: true,
  },
  {
    label: 'Outlook',
    short: 'O',
    badge: 'bg-sky-500/15 text-sky-400',
    href: `https://outlook.live.com/mail/0/deeplink/compose?to=${email}&subject=${s}&body=${body}`,
    external: true,
  },
  {
    label: 'Default mail app',
    short: '@',
    badge: 'bg-primary-500/15 text-primary-400',
    href: `mailto:${email}?subject=${s}&body=${body}`,
    external: false,
  },
]

function onDocClick(e) {
  if (open.value && root.value && !root.value.contains(e.target)) open.value = false
}
function onKey(e) {
  if (e.key === 'Escape') open.value = false
}

onMounted(() => {
  document.addEventListener('click', onDocClick)
  document.addEventListener('keydown', onKey)
})
onUnmounted(() => {
  document.removeEventListener('click', onDocClick)
  document.removeEventListener('keydown', onKey)
})
</script>
