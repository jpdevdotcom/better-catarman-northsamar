<script setup lang="ts">
import { ArrowRight, TreePalm } from '@lucide/vue'
import { site } from '~/data/site'

// A thin strip at the very top of every page pointing to Visit Catarman, the sister travel guide.
// Navy and sun-gold are Visit Catarman's own colours, so it reads as a different site from the blue hotline bar.
const { t } = useT()
</script>

<template>
  <div class="bg-[#0b1f44] text-white">
    <a
      :href="site.tourismWebsite"
      target="_blank"
      rel="noopener"
      class="group container-page flex h-8 items-center justify-center gap-2 text-[13px]"
    >
      <TreePalm class="size-3.5 shrink-0 text-[#ebcb4b]" aria-hidden="true" />
      <span class="truncate">
        <span class="hidden text-white/75 sm:inline">{{ t('Visiting Catarman? Places, festivals and food are on') }}</span>
        <span class="text-white/75 sm:hidden">{{ t('Travel guide:') }}</span>
        <span class="ml-1 font-semibold text-[#ebcb4b] underline-offset-4 group-hover:underline">Visit Catarman</span>
      </span>
      <ArrowRight class="size-3.5 shrink-0 text-[#ebcb4b] transition-transform group-hover:translate-x-0.5" aria-hidden="true" />
      <span class="sr-only">({{ t('opens in a new tab') }})</span>
    </a>
  </div>
</template>
