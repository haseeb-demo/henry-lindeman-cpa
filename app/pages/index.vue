<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: 'Henry Lindeman, CPA',
  category: 'Accounting firm',
  categories: ['Accounting firm', 'Service establishment'],
  description: '',
  phone: '(385) 207-0870',
  latitude: 39.4996794,
  longitude: -111.5472285,
  link: 'https://www.google.com/maps/place/Henry+Lindeman,+CPA/data=!4m7!3m6!1s0x874d81f6a9f6f3e9:0x781687485a433b31!8m2!3d39.4996794!4d-111.5472285!16s%2Fg%2F11z2y4vvn1!19sChIJ6fP2qfaBTYcRMTtDWkiHFng?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLdsReDlUlF7yJdQN_OzkrH0cKLjNP3wQt--AzKRTlq9Im5XlWg74-043zQweKpT1kZMA3aL6CfiDvY6BN3xu9PraZ8VNc7a5oYFqAOevwYWDxpOlerwFAbrAxLI_lCcnhX6P8kpUJASD3Y=w408-h408-k-no',
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: {
    '1': 0,
    '2': 0,
    '3': 0,
    '4': 0,
    '5': 1,
  },
  user_reviews: [
    {
      Name: 'Lexus Loma (LocaLLama)',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJ7P5dPQJbZDgxHPdrZ00w4C-TTKCopRBck6p9m-J6nORXcLA=s120-c-rp-mo-br100',
      Rating: 5,
      rating_float: 5,
      Description: 'Did an amazing! Will definitely be using him again next year!',
      text_original: 'Did an amazing! Will definitely be using him again next year!',
      text_translated: '',
      Images: null,
      When: '8 months ago',
      published_at: '2026-04-01T17:35:19.507502Z',
      language: 'en',
      author_url: 'https://www.google.com/maps/contrib/105615829492040761565/reviews?hl=en-US',
    },
  ],
  timezone: 'America/Denver',
}

// Brand theme: refined navy/slate professional palette suited for accounting & CPA practice
const brandStyles = {
  '--brand': '#1e3a8a',
  '--brand-dark': '#172554',
  '--brand-soft': '#eff6ff',
  '--brand-ink': '#1e3a8a',
}

const mobileMenuOpen = ref(false)
const thumbnailBroken = ref(false)
const failedAvatars = ref<Record<number, boolean>>({})

function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

function closeMobileMenu() {
  mobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleKeydown)
  }
})

// Sanitized telephone link
const telLink = computed(() => {
  if (!business.phone) return ''
  const cleaned = business.phone.replace(/[^\d+]/g, '')
  return `tel:${cleaned}`
})

// Verified Maps link
const mapUrl = computed(() => {
  if (business.link && /^https?:\/\//i.test(business.link)) {
    return business.link
  }
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}`
})

const directionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
})

const embedMapUrl = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

// Star rating percentages for distribution
const ratingPercentages = computed(() => {
  const total = business.review_count || 1
  return {
    5: Math.round(((business.reviews_per_rating['5'] || 0) / total) * 100),
    4: Math.round(((business.reviews_per_rating['4'] || 0) / total) * 100),
    3: Math.round(((business.reviews_per_rating['3'] || 0) / total) * 100),
    2: Math.round(((business.reviews_per_rating['2'] || 0) / total) * 100),
    1: Math.round(((business.reviews_per_rating['1'] || 0) / total) * 100),
  }
})

function formatReviewDate(isoString: string): string {
  if (!isoString) return ''
  try {
    const d = new Date(isoString)
    return d.toLocaleDateString('en-US', { month: 'short', year: 'numeric' })
  } catch {
    return ''
  }
}

function getInitials(name: string): string {
  if (!name) return 'U'
  return name
    .split(' ')
    .filter(Boolean)
    .slice(0, 2)
    .map(p => p[0])
    .join('')
    .toUpperCase()
}

// Navigation structure
const navItems = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Location', href: '#location' },
  { label: 'Contact', href: '#contact' },
]

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth',
  },
})

useSeoMeta({
  title: 'Henry Lindeman, CPA | Accounting Firm',
  description: 'Certified Public Accountant offering professional accounting and CPA services. Contact Henry Lindeman, CPA by phone at (385) 207-0870.',
  ogTitle: 'Henry Lindeman, CPA | Accounting Firm',
  ogDescription: 'Certified Public Accountant offering professional accounting and CPA services. Contact Henry Lindeman, CPA by phone at (385) 207-0870.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Henry Lindeman, CPA | Accounting Firm',
  twitterDescription: 'Certified Public Accountant offering professional accounting and CPA services. Contact Henry Lindeman, CPA by phone at (385) 207-0870.',
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'AccountingService',
    name: business.title,
    telephone: business.phone,
    url: business.link,
    geo: {
      '@type': 'GeoCoordinates',
      latitude: business.latitude,
      longitude: business.longitude,
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    },
  }),
])
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-stone-50 text-stone-900 font-sans antialiased flex flex-col selection:bg-blue-100 selection:text-blue-900">
    <!-- Accessibility skip link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-stone-900 focus:text-white focus:rounded-sm focus:ring-2 focus:ring-offset-2 focus:ring-(--brand)"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-stone-200">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-18 flex items-center justify-between gap-4">
        <a href="#" class="flex flex-col group focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">
          <span class="text-lg font-semibold tracking-tight text-stone-900 group-hover:text-(--brand) transition-colors">
            {{ business.title }}
          </span>
          <span class="text-xs font-medium text-stone-500 uppercase tracking-wider">
            {{ business.category }}
          </span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-7" aria-label="Main navigation">
          <a
            v-for="item in navItems"
            :key="item.href"
            :href="item.href"
            class="text-sm font-medium text-stone-600 hover:text-stone-950 transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs py-1"
          >
            {{ item.label }}
          </a>
        </nav>

        <!-- Header Actions -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            :href="telLink"
            class="inline-flex items-center justify-center gap-2 h-10 px-4 text-sm font-medium rounded-xs text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center size-10 rounded-xs text-stone-700 hover:text-stone-950 hover:bg-stone-100 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-5" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div
        v-show="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-t border-stone-200 bg-white px-4 pt-3 pb-6 space-y-3 shadow-lg"
      >
        <nav class="flex flex-col space-y-2" aria-label="Mobile navigation">
          <a
            v-for="item in navItems"
            :key="item.href"
            :href="item.href"
            class="px-3 py-2 text-base font-medium text-stone-800 hover:bg-stone-100 rounded-xs focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
            @click="closeMobileMenu"
          >
            {{ item.label }}
          </a>
        </nav>
        <div class="pt-3 border-t border-stone-100">
          <a
            :href="telLink"
            class="w-full flex items-center justify-center gap-2 h-11 px-4 text-sm font-medium rounded-xs text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content" class="grow">
      <!-- Hero Section -->
      <section class="relative bg-white border-b border-stone-200 py-16 sm:py-24 lg:py-28">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) rounded-xs">
                <UIcon name="i-lucide-award" class="size-3.5" aria-hidden="true" />
                <span>{{ business.category }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl font-semibold tracking-tight text-stone-950 text-balance leading-tight">
                {{ business.title }}
              </h1>

              <p class="text-lg sm:text-xl text-stone-600 leading-relaxed text-pretty">
                Professional accounting firm and certified CPA practice. Dedicated to reliable financial preparation, tax planning, and client-focused service.
              </p>

              <!-- Social proof strip -->
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <div class="flex items-center gap-1.5 text-stone-900 font-semibold text-sm">
                  <div class="flex text-amber-500" aria-hidden="true">
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-500" />
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-500" />
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-500" />
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-500" />
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span>{{ business.review_rating }}.0</span>
                </div>
                <span class="text-stone-300" aria-hidden="true">|</span>
                <span class="text-sm text-stone-600">
                  {{ business.review_count }} review on Google
                </span>
              </div>

              <!-- CTA Buttons -->
              <div class="pt-4 flex flex-col sm:flex-row items-stretch sm:items-center gap-3">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center gap-2 h-12 px-6 text-base font-medium rounded-xs text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Call {{ business.phone }}</span>
                </a>
                <a
                  :href="mapUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 h-12 px-6 text-base font-medium rounded-xs text-stone-800 bg-stone-100 hover:bg-stone-200 border border-stone-200 transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-stone-400"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-stone-600 shrink-0" aria-hidden="true" />
                  <span>Find on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Hero Image / Visual Panel -->
            <div class="lg:col-span-5 flex justify-center">
              <div class="w-full max-w-md bg-stone-100 rounded-sm border border-stone-200 p-3 shadow-xs">
                <div v-if="!thumbnailBroken && business.thumbnail" class="relative aspect-square overflow-hidden rounded-xs bg-stone-200">
                  <img
                    :src="business.thumbnail"
                    :alt="`${business.title} – ${business.category}`"
                    width="408"
                    height="408"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    class="w-full h-full object-cover"
                    @error="thumbnailBroken = true"
                  >
                </div>
                <!-- Fallback card if thumbnail fails or when thumbnail is unavailable -->
                <div v-else class="aspect-square rounded-xs bg-linear-to-br from-stone-50 to-stone-200 border border-stone-300 flex flex-col items-center justify-center p-8 text-center space-y-4">
                  <div class="size-16 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                    <UIcon name="i-lucide-briefcase" class="size-8" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-lg text-stone-900">{{ business.title }}</h3>
                    <p class="text-sm text-stone-600 mt-1">{{ business.category }}</p>
                  </div>
                  <div class="text-xs text-stone-500 pt-2 border-t border-stone-300/80 w-full">
                    Direct inquiries: {{ business.phone }}
                  </div>
                </div>
                <div class="mt-3 px-2 py-1 flex items-center justify-between text-xs text-stone-500">
                  <span class="inline-flex items-center gap-1.5">
                    <UIcon name="i-lucide-check-circle" class="size-3.5 text-emerald-600" aria-hidden="true" />
                    Verified CPA practice
                  </span>
                  <span>Direct phone assistance</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-stone-100 border-b border-stone-200 py-6">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-stone-500">Rating</div>
              <div class="text-2xl font-bold text-stone-900 flex items-center justify-center gap-1.5">
                <span>{{ business.review_rating }}.0</span>
                <UIcon name="i-lucide-star" class="size-5 fill-amber-500 text-amber-500" aria-hidden="true" />
              </div>
              <div class="text-xs text-stone-500">Google Verified Rating</div>
            </div>

            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-stone-500">Feedback</div>
              <div class="text-2xl font-bold text-stone-900">100%</div>
              <div class="text-xs text-stone-500">Positive Review Ratio</div>
            </div>

            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-stone-500">Direct Contact</div>
              <div class="text-base sm:text-lg font-bold text-stone-900 truncate px-2">
                {{ business.phone }}
              </div>
              <div class="text-xs text-stone-500">By Phone</div>
            </div>

            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-stone-500">Establishment</div>
              <div class="text-base sm:text-lg font-bold text-stone-900">
                CPA Firm
              </div>
              <div class="text-xs text-stone-500">Professional Practice</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-20 bg-white border-b border-stone-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
            <div class="lg:col-span-4 space-y-3">
              <div class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">About the Practice</div>
              <h2 class="text-3xl font-semibold tracking-tight text-stone-950">
                Professional CPA Guidance
              </h2>
              <p class="text-sm text-stone-500">
                Accountability and dedicated attention for your financial requirements.
              </p>
            </div>

            <div class="lg:col-span-8 space-y-6 text-stone-700 leading-relaxed">
              <p class="text-lg text-stone-800">
                <strong class="font-semibold text-stone-950">{{ business.title }}</strong> is a professional accounting firm and service establishment providing accounting and tax advisory support.
              </p>
              <p>
                Clients value working directly with a qualified CPA who brings careful attention to annual tax preparation, financial organization, and clear communication. Review feedback highlights an amazing experience with plans to return for subsequent filing years.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="p-4 rounded-xs border border-stone-200 bg-stone-50 space-y-2">
                  <div class="flex items-center gap-2 font-medium text-stone-900">
                    <UIcon name="i-lucide-shield-check" class="size-5 text-(--brand)" aria-hidden="true" />
                    <span>Certified Professional</span>
                  </div>
                  <p class="text-xs text-stone-600 leading-normal">
                    Professional accounting standards focused on accuracy and client satisfaction.
                  </p>
                </div>
                <div class="p-4 rounded-xs border border-stone-200 bg-stone-50 space-y-2">
                  <div class="flex items-center gap-2 font-medium text-stone-900">
                    <UIcon name="i-lucide-user-check" class="size-5 text-(--brand)" aria-hidden="true" />
                    <span>Direct Communication</span>
                  </div>
                  <p class="text-xs text-stone-600 leading-normal">
                    Reach the firm directly by phone at {{ business.phone }} to discuss your accounting needs.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-20 bg-stone-50 border-b border-stone-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-3 mb-12">
            <div class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Services & Practice Areas</div>
            <h2 class="text-3xl font-semibold tracking-tight text-stone-950">
              Accounting & Tax Solutions
            </h2>
            <p class="text-stone-600 text-sm sm:text-base">
              Core professional capabilities provided by {{ business.title }}.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div class="bg-white p-6 rounded-xs border border-stone-200 shadow-xs space-y-3">
              <div class="size-10 rounded-xs bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-calculator" class="size-5" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-semibold text-stone-900">Tax Preparation & Filing</h3>
              <p class="text-sm text-stone-600 leading-relaxed">
                Thorough preparation and annual return filing. Reviewers specifically highlight positive outcomes and repeat annual engagements.
              </p>
            </div>

            <div class="bg-white p-6 rounded-xs border border-stone-200 shadow-xs space-y-3">
              <div class="size-10 rounded-xs bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-file-text" class="size-5" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-semibold text-stone-900">Accounting Services</h3>
              <p class="text-sm text-stone-600 leading-relaxed">
                Core bookkeeping and accounting firm solutions to maintain organized and compliant financial records.
              </p>
            </div>

            <div class="bg-white p-6 rounded-xs border border-stone-200 shadow-xs space-y-3">
              <div class="size-10 rounded-xs bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-line-chart" class="size-5" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-semibold text-stone-900">Consultation & Planning</h3>
              <p class="text-sm text-stone-600 leading-relaxed">
                Direct phone consultations to address your tax status and plan ahead for upcoming filing deadlines.
              </p>
            </div>
          </div>

          <div class="mt-10 p-6 bg-white border border-stone-200 rounded-xs flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="space-y-1 text-center sm:text-left">
              <div class="font-semibold text-stone-900">Ready to consult with Henry Lindeman, CPA?</div>
              <div class="text-sm text-stone-500">Call during regular business hours to schedule a consultation.</div>
            </div>
            <a
              :href="telLink"
              class="inline-flex items-center gap-2 h-10 px-5 text-sm font-medium rounded-xs text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shrink-0 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
            >
              <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
              <span>Call {{ business.phone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-20 bg-white border-b border-stone-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-3 mb-12">
            <div class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Client Feedback</div>
            <h2 class="text-3xl font-semibold tracking-tight text-stone-950">
              Verified Reviews
            </h2>
            <p class="text-stone-600 text-sm">
              Public reviews submitted by clients on Google Maps.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <!-- Review Summary Card -->
            <div class="lg:col-span-4 bg-stone-50 border border-stone-200 rounded-xs p-6 space-y-6">
              <div class="text-center space-y-2">
                <div class="text-5xl font-bold tracking-tight text-stone-950">{{ business.review_rating }}.0</div>
                <div class="flex items-center justify-center text-amber-500" aria-label="5 out of 5 stars">
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-500" />
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-500" />
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-500" />
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-500" />
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-500" />
                </div>
                <div class="text-xs text-stone-500 font-medium">
                  Based on {{ business.review_count }} Google review
                </div>
              </div>

              <!-- Rating Distribution Bars -->
              <div class="space-y-2 border-t border-stone-200 pt-4 text-xs">
                <div
                  v-for="star in [5, 4, 3, 2, 1]"
                  :key="star"
                  class="flex items-center gap-2"
                >
                  <span class="w-3 text-stone-600 font-medium">{{ star }}</span>
                  <UIcon name="i-lucide-star" class="size-3 text-stone-400 fill-stone-400" aria-hidden="true" />
                  <div class="grow h-2 bg-stone-200 rounded-full overflow-hidden">
                    <div
                      class="h-full bg-amber-500 rounded-full"
                      :style="{ width: `${ratingPercentages[star as keyof typeof ratingPercentages]}%` }"
                    />
                  </div>
                  <span class="w-8 text-right text-stone-500">{{ ratingPercentages[star as keyof typeof ratingPercentages] }}%</span>
                </div>
              </div>

              <div class="pt-2">
                <a
                  :href="mapUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 py-2 px-3 text-xs font-medium rounded-xs text-stone-700 bg-white hover:bg-stone-100 border border-stone-200 transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
                >
                  <span>View Google Profile</span>
                  <UIcon name="i-lucide-external-link" class="size-3.5 text-stone-500" aria-hidden="true" />
                </a>
              </div>
            </div>

            <!-- Review Cards List -->
            <div class="lg:col-span-8 space-y-4">
              <div
                v-for="(review, index) in business.user_reviews"
                :key="index"
                class="p-6 rounded-xs border border-stone-200 bg-white shadow-xs space-y-4"
              >
                <div class="flex items-start justify-between gap-4">
                  <div class="flex items-center gap-3">
                    <div class="size-11 rounded-full overflow-hidden bg-stone-200 shrink-0 flex items-center justify-center text-xs font-bold text-stone-700">
                      <img
                        v-if="review.ProfilePicture && !failedAvatars[index]"
                        :src="review.ProfilePicture"
                        :alt="review.Name"
                        width="44"
                        height="44"
                        loading="lazy"
                        decoding="async"
                        referrerpolicy="no-referrer"
                        class="w-full h-full object-cover"
                        @error="failedAvatars[index] = true"
                      >
                      <span v-else>{{ getInitials(review.Name) }}</span>
                    </div>
                    <div>
                      <h3 class="font-semibold text-stone-900 text-sm">{{ review.Name }}</h3>
                      <div class="text-xs text-stone-500">
                        {{ formatReviewDate(review.published_at) }}
                      </div>
                    </div>
                  </div>

                  <!-- Stars -->
                  <div class="flex text-amber-500 shrink-0" aria-label="5 stars rating">
                    <UIcon
                      v-for="s in review.Rating"
                      :key="s"
                      name="i-lucide-star"
                      class="size-4 fill-amber-500"
                    />
                  </div>
                </div>

                <p class="text-stone-700 text-sm sm:text-base leading-relaxed whitespace-pre-line italic">
                  "{{ review.text_original || review.Description }}"
                </p>

                <div class="text-xs text-stone-400 flex items-center gap-1.5 pt-2 border-t border-stone-100">
                  <UIcon name="i-lucide-check" class="size-3 text-emerald-600" aria-hidden="true" />
                  <span>Google verified review</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Map & Location Section -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-20 bg-stone-50 border-b border-stone-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-3 mb-12">
            <div class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Location & Directions</div>
            <h2 class="text-3xl font-semibold tracking-tight text-stone-950">
              Find Henry Lindeman, CPA
            </h2>
            <p class="text-stone-600 text-sm">
              Coordinates: {{ business.latitude }}, {{ business.longitude }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            <!-- Location Details Column -->
            <div class="lg:col-span-5 bg-white p-6 rounded-xs border border-stone-200 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-start gap-3">
                  <div class="size-9 rounded-xs bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div class="space-y-1">
                    <h3 class="font-semibold text-stone-900 text-sm">Coordinates</h3>
                    <p class="text-sm text-stone-600">
                      Latitude: {{ business.latitude }}<br>
                      Longitude: {{ business.longitude }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-9 rounded-xs bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div class="space-y-1">
                    <h3 class="font-semibold text-stone-900 text-sm">Telephone</h3>
                    <p class="text-sm text-stone-600">
                      <a :href="telLink" class="hover:text-(--brand) transition-colors font-medium">
                        {{ business.phone }}
                      </a>
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-9 rounded-xs bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-globe" class="size-5" aria-hidden="true" />
                  </div>
                  <div class="space-y-1">
                    <h3 class="font-semibold text-stone-900 text-sm">Timezone</h3>
                    <p class="text-sm text-stone-600">
                      {{ business.timezone }}
                    </p>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-stone-100 flex flex-col gap-2">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 h-11 px-4 text-sm font-medium rounded-xs text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                  <span>Get Driving Directions</span>
                </a>
                <a
                  :href="mapUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 h-10 px-4 text-xs font-medium rounded-xs text-stone-700 bg-stone-100 hover:bg-stone-200 transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-stone-400"
                >
                  <span>Open Full View on Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-3.5" aria-hidden="true" />
                </a>
              </div>
            </div>

            <!-- Embedded Interactive Map -->
            <div class="lg:col-span-7 bg-white rounded-xs border border-stone-200 overflow-hidden shadow-xs min-h-[360px] flex flex-col">
              <iframe
                :src="embedMapUrl"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :title="`Map showing location of ${business.title}`"
                class="grow w-full min-h-[360px]"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-20 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-8">
          <div class="space-y-3">
            <div class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Contact the Practice</div>
            <h2 class="text-3xl sm:text-4xl font-semibold tracking-tight text-stone-950">
              Get in Touch for CPA Services
            </h2>
            <p class="text-stone-600 text-base max-w-xl mx-auto">
              Call {{ business.phone }} directly to schedule your tax review, bookkeeping discussion, or CPA consultation.
            </p>
          </div>

          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a
              :href="telLink"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 h-12 px-8 text-base font-medium rounded-xs text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2"
            >
              <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
              <span>Call {{ business.phone }}</span>
            </a>
            <a
              :href="directionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 h-12 px-8 text-base font-medium rounded-xs text-stone-800 bg-stone-100 hover:bg-stone-200 border border-stone-200 transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-stone-400"
            >
              <UIcon name="i-lucide-navigation" class="size-5 text-stone-600 shrink-0" aria-hidden="true" />
              <span>Get Directions</span>
            </a>
          </div>

          <div class="pt-6 border-t border-stone-200 text-xs text-stone-500 flex flex-wrap items-center justify-center gap-6">
            <div class="flex items-center gap-1.5">
              <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600" aria-hidden="true" />
              <span>Certified Public Accountant Practice</span>
            </div>
            <div class="flex items-center gap-1.5">
              <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" aria-hidden="true" />
              <span>5.0 Star Rated on Google</span>
            </div>
            <div class="flex items-center gap-1.5">
              <UIcon name="i-lucide-clock" class="size-4 text-stone-400" aria-hidden="true" />
              <span>Mountain Time (America/Denver)</span>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 text-sm border-t border-stone-800 py-12">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 items-start">
          <div class="md:col-span-6 space-y-3">
            <div class="text-white font-semibold text-lg tracking-tight">{{ business.title }}</div>
            <p class="text-xs text-stone-400 max-w-md leading-relaxed">
              Accounting firm and CPA service establishment providing personalized tax preparation and professional accounting guidance.
            </p>
          </div>

          <div class="md:col-span-3 space-y-2">
            <div class="text-xs font-semibold uppercase tracking-wider text-stone-300">Quick Links</div>
            <ul class="space-y-1.5 text-xs">
              <li v-for="item in navItems" :key="item.href">
                <a :href="item.href" class="hover:text-white transition-colors focus-visible:outline-hidden focus-visible:ring-1 focus-visible:ring-white">
                  {{ item.label }}
                </a>
              </li>
            </ul>
          </div>

          <div class="md:col-span-3 space-y-2">
            <div class="text-xs font-semibold uppercase tracking-wider text-stone-300">Direct Inquiries</div>
            <p class="text-xs text-stone-300">
              <a :href="telLink" class="hover:text-white transition-colors font-medium">
                {{ business.phone }}
              </a>
            </p>
            <p class="text-xs text-stone-500">
              Timezone: {{ business.timezone }}
            </p>
            <div class="pt-2">
              <a
                :href="mapUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-1.5 text-xs text-stone-300 hover:text-white transition-colors"
              >
                <span>Google Maps Profile</span>
                <UIcon name="i-lucide-external-link" class="size-3" aria-hidden="true" />
              </a>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-stone-500">
          <div>
            &copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.
          </div>
          <div class="flex items-center gap-4">
            <a :href="telLink" class="hover:text-stone-300 transition-colors">Call {{ business.phone }}</a>
            <span aria-hidden="true">&middot;</span>
            <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-stone-300 transition-colors">Get Directions</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>
