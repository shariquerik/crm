<!--
  The seam on the sidebar's right edge: click it, or the round button that shows on hover, to
  collapse or expand. Customize sidebar sits under that button. Placed right after the
  `peer/sidebar` Sidebar, inside a wrapper as wide as it.
-->
<template>
  <div
    class="peer/edge absolute inset-y-0 left-full z-10 w-2 -translate-x-1/2"
    :class="collapsed ? 'cursor-e-resize' : 'cursor-w-resize'"
    aria-hidden="true"
    @click="emit('toggle')"
  />

  <div
    class="absolute left-full top-2/3 z-20 flex -translate-x-1/2 -translate-y-3 flex-col gap-1.5 opacity-0 transition-opacity focus-within:opacity-100 hover:opacity-100 peer-hover/edge:opacity-100 peer-hover/sidebar:opacity-100"
  >
    <button
      type="button"
      :class="BUTTON"
      :aria-label="collapsed ? __('Expand sidebar') : __('Collapse sidebar')"
      :aria-expanded="!collapsed"
      @click="emit('toggle')"
    >
      <span
        class="lucide-chevron-left size-4 transition-transform"
        :class="{ 'rotate-180': collapsed }"
        aria-hidden="true"
      />
    </button>
    <Tooltip :text="__('Customize sidebar')" side="right">
      <button
        type="button"
        :class="BUTTON"
        :aria-label="__('Customize sidebar')"
        @click="emit('customize')"
      >
        <span class="lucide-pencil size-3.5" aria-hidden="true" />
      </button>
    </Tooltip>
  </div>
</template>

<script setup>
import { Tooltip } from 'frappe-ui'

defineProps({
  collapsed: { type: Boolean, default: false },
})

const emit = defineEmits(['toggle', 'customize'])

const BUTTON =
  'flex size-6 items-center justify-center rounded-full border border-outline-gray-2 bg-surface-base text-ink-gray-5 shadow-sm hover:bg-surface-gray-2 hover:text-ink-gray-7 focus-visible:focus-ring'
</script>
