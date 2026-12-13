<script setup lang="ts">
import { ArrowUpRight, CalendarDays, Compass, MapPin, Utensils } from '@lucide/vue'
import { site } from '~/data/site'

/**
 * Introduces Visit Catarman, the sister travel guide at visit.bettercatarman.org.
 * Photo: Northern Samar Provincial Capitol, from the Proud Nortehanon Facebook page.
 */
const { t } = useT()

const highlights = [
  { icon: MapPin, title: 'Places', text: 'Dalakit Beach, the cathedral, and day trips to Biri and Capul', path: '/places' },
  { icon: CalendarDays, title: 'Festivals', text: 'Fiestas and celebrations through the year', path: '/festivals' },
  { icon: Utensils, title: 'Food', text: 'Binagol, moron, kinilaw and other local dishes', path: '/food' },
  { icon: Compass, title: 'Plan your trip', text: 'Getting here by air, sea and land, and when to come', path: '/plan' },
]

// Same photo and credit as on Visit Catarman: posted by the Proud Nortehanon Facebook page.
const photoCredit = 'https://www.facebook.com/PROUDNORTEHANON/posts/northern-samar-provincial-capitol-catarman-northern-samar-philippines-by-emil-an/1537949611700722/'
</script>

<template>
  <section aria-labelledby="visit-catarman-heading" class="grid overflow-hidden border lg:grid-cols-5">
    <figure class="relative min-h-64 lg:col-span-2 lg:min-h-full">
      <img
        src="/images/visit-catarman-capitol.jpg"
        alt="Northern Samar Provincial Capitol at sunset, with the Philippine flag and the statue in front of its white portico"
        class="absolute inset-0 size-full object-cover"
        width="1080"
        height="1351"
        loading="lazy"
        decoding="async"
      >
      <figcaption class="absolute bottom-0 right-0 bg-black/55 px-2 py-1 text-[11px] text-white/90">
        Provincial Capitol ·
        <a :href="photoCredit" target="_blank" rel="noopener" class="underline-offset-2 hover:underline">Photo: Proud Nortehanon</a>
      </figcaption>
    </figure>

    <div class="p-6 sm:p-8 lg:col-span-3">
      <p class="text-sm font-semibold uppercase tracking-wider text-primary">{{ t('Our travel guide') }}</p>
      <h2 id="visit-catarman-heading" class="mt-2 text-2xl font-bold sm:text-3xl">
        {{ t('Visiting Catarman? Meet Visit Catarman.') }}
      </h2>
      <p class="mt-3 max-w-2xl text-muted-foreground">
        {{ t('BetterCatarman.org is for residents dealing with the municipal government. Visit Catarman is its sister site for travellers: where to go, what to eat, and how to get to the gateway of Northern Samar.') }}
      </p>

      <ul class="mt-6 grid gap-px border bg-border sm:grid-cols-2">
        <li v-for="h in highlights" :key="h.path" class="bg-background">
          <a
            :href="`${site.tourismWebsite}${h.path}`"
            target="_blank"
            rel="noopener"
            class="group flex h-full items-start gap-3 p-4 transition-colors hover:bg-accent"
          >
            <span class="grid size-9 shrink-0 place-items-center bg-secondary text-primary group-hover:bg-background">
              <component :is="h.icon" class="size-4" aria-hidden="true" />
            </span>
            <span class="min-w-0">
              <span class="block text-sm font-semibold leading-snug">{{ t(h.title) }}</span>
              <span class="block text-sm leading-snug text-muted-foreground">{{ t(h.text) }}</span>
            </span>
          </a>
        </li>
      </ul>

      <a
        :href="site.tourismWebsite"
        target="_blank"
        rel="noopener"
        class="mt-6 inline-flex items-center gap-2 bg-primary px-5 py-2.5 font-semibold text-primary-foreground transition-colors hover:bg-primary/90"
      >
        {{ t('Go to visit.bettercatarman.org') }} <ArrowUpRight class="size-4" aria-hidden="true" />
        <span class="sr-only">({{ t('opens in a new tab') }})</span>
      </a>
    </div>
  </section>
</template>
