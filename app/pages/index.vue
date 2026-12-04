<script setup lang="ts">
definePageMeta({
  layout: false,
})

useSeoMeta({
  title: '321.ly — Private link shortener',
  description: 'Short links for the 321.ly team.',
  robots: 'noindex',
})

const year = new Date().getFullYear()
</script>

<template>
  <div class="flex min-h-svh flex-col bg-background text-foreground">
    <main class="flex flex-1 flex-col items-center justify-center px-6 text-center">
      <div class="mb-8 flex size-20 items-center justify-center rounded-2xl bg-foreground text-3xl font-black text-background">
        321
      </div>

      <h1 class="text-5xl font-black tracking-tight sm:text-6xl">
        321.ly
      </h1>

      <p class="mt-4 max-w-md text-lg text-muted-foreground">
        A private link shortener. Short links on this domain are created by our team only.
      </p>

      <p class="mt-2 max-w-md text-sm text-muted-foreground">
        If someone sent you a 321.ly link, open it and it will take you straight to where it points.
      </p>
    </main>

    <footer class="flex items-center justify-between px-6 py-6 text-xs text-muted-foreground">
      <span>© {{ year }} 321.ly</span>
      <NuxtLink to="/dashboard" class="hover:text-foreground">
        Team sign-in
      </NuxtLink>
    </footer>
  </div>
</template>
