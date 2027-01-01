<script setup lang="ts">
import { computed, ref } from 'vue'
import { useData, useRouter } from 'vitepress'

const { page } = useData()
const router = useRouter()

const rel = computed(() => page.value.relativePath)
const isV1 = computed(() => rel.value.startsWith('1.0/'))
const isV20 = computed(() => rel.value.startsWith('2.0/'))
const isV21 = computed(() => rel.value.startsWith('2.1/'))
const isV23 = computed(() => rel.value.startsWith('2.3/'))
const isJa = computed(() => {
  const p = rel.value
  return (
    p.startsWith('ja/') ||
    p.startsWith('1.0/ja/') ||
    p.startsWith('2.0/ja/') ||
    p.startsWith('2.1/ja/') ||
    p.startsWith('2.2/ja/') ||
    p.startsWith('2.3/ja/')
  )
})

const currentVersion = computed(() =>
  isV1.value ? '1.0' : isV20.value ? '2.0' : isV21.value ? '2.1' : isV23.value ? '2.3' : '2.2',
)

// The current stable (2.2) is unversioned at the root; older versions
// live under their own directories. Switching jumps to that version's home.
const latestLink = computed(() => (isJa.value ? '/ja/' : '/'))
const v23Link = computed(() => (isJa.value ? '/2.3/ja/' : '/2.3/'))
const v21Link = computed(() => (isJa.value ? '/2.1/ja/' : '/2.1/'))
const v20Link = computed(() => (isJa.value ? '/2.0/ja/' : '/2.0/'))
const v1Link = computed(() => (isJa.value ? '/1.0/ja/' : '/1.0/'))

const open = ref(false)

function navigate(url: string) {
  open.value = false
  router.go(url)
}
</script>

<template>
  <div class="VPVersionSwitcher" @mouseenter="open = true" @mouseleave="open = false">
    <button class="version-button" :aria-expanded="open">
      {{ currentVersion }}
      <span class="vpi-chevron-down" />
    </button>
    <div v-if="open" class="version-menu">
      <a
        class="version-item"
        :class="{ active: isV23 }"
        :href="v23Link"
        @click.prevent="navigate(v23Link)"
      >2.3 (dev)</a>
      <a
        class="version-item"
        :class="{ active: !isV1 && !isV20 && !isV21 && !isV23 }"
        :href="latestLink"
        @click.prevent="navigate(latestLink)"
      >2.2</a>
      <a
        class="version-item"
        :class="{ active: isV21 }"
        :href="v21Link"
        @click.prevent="navigate(v21Link)"
      >2.1</a>
      <a
        class="version-item"
        :class="{ active: isV20 }"
        :href="v20Link"
        @click.prevent="navigate(v20Link)"
      >2.0</a>
      <a
        class="version-item"
        :class="{ active: isV1 }"
        :href="v1Link"
        @click.prevent="navigate(v1Link)"
      >1.0</a>
    </div>
  </div>
</template>
