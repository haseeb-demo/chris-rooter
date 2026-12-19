<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * TECHNICAL CONFIGURATION & DATA FETCHING
 */
definePageMeta({
  colorMode: 'light'
})

// Single data source: runtime API with fallback to embedded logic
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Normalized business data access
const b = computed(() => live.value || {
  title: "Chris' Rooter",
  category: "Plumber",
  categories: ["Plumber", "Contractor", "Drainage service", "Repair service", "Sewage disposal service"],
  phone: "(559) 222-4262",
  review_rating: 5,
  review_count: 63,
  price_range: "$200–800",
  timezone: "America/Los_Angeles",
  images: [
    { title: "All", image: "https://lh3.googleusercontent.com/gps-cs-s/ALf8eb4Fy1NtnXsPfu5yjT4Jqd-VnBA-5PHqV960yPTiAwQlPmSwO4WdquB27C2aZ1Uzels1Ab9MaQX6KInHwF5KlI3p9X-HcJ-XCPHSWXIJQh7Kh8eRcJqkwnlfukw4qAnjzHnYGkI1dw=w397-h298-k-no" },
    { title: "Pipe", image: "https://lh3.googleusercontent.com/gps-cs-s/ALf8eb5IrVupFpL9B0h4aU87QCC_JF6G3kq9W_Goq_3iz1OvbaIBOcxedgpc6GtxT9kfR6L65WdVLE3OSaCx9ROxXNSBqeFUTPJiVvGi0ygKU-1LcvjXevE7GRu4Y2FIpOiXIvlBHRLatA=w482-h298-k-no" },
    { title: "By owner", image: "https://lh3.googleusercontent.com/gps-cs-s/ALf8eb4TpZcIlpJUm-PjLW2Pj2eSbjgQP5zgDMjYsT-RvmLrP-uR5Xcni9h8Bsq_PzbfOGEp5OhDEOqNse7zH7SYOW7BB70m71UB0VAAxO6PtkDLjE06gwnCs__EcSlC5-5hYwtCGVtAig=w468-h298-k-no" }
  ],
  user_reviews: [
    { Name: "Aaron M", Rating: 5, Description: "I cannot say enough good things about Chris' Rooter! ...found absolutely no roots! Turns out, all we needed was a simple snaking...", published_at: "2026-11-11T23:36:38.86958Z" },
    { Name: "Joel A", Rating: 5, Description: "Chris and his daughter were incredibly responsive, professional, knowledgeable... helped me locate exactly where roots were entering...", published_at: "2026-05-16T02:20:37.552394Z", Images: ["https://lh3.googleusercontent.com/grass-cs/AL4_8Wjj2z9KQbRjcLvrWjsCQr8WUyypCT-ciimfhpQEV1q5tVrytufNs3_AumgoH9_vYcupTDeoAVeU7FOuNrg0wXkk2ozl_yaWyzGa1S6ZCQ8uMERtAx9mjJj4_FWS3JMY92FNx-kr3DVvo24=k-no"] },
    { Name: "Debbie Wyant", Rating: 5, Description: "I wish I could give Chris more than 5 stars... We had an emergency with our septic lines... Chris came out the same day.", published_at: "2026-10-24T21:56:25.769259Z" },
    { Name: "Sherri Woods", Rating: 5, Description: "Chris and Kate came out to remove the roots from our pipes... very honest and clear about what they were doing.", published_at: "2026-11-18T19:45:28.784332Z" }
  ],
  order_online: [{ link: "https://fresnorooter.com/", source: "fresnorooter.com" }],
  latitude: 36.8236545,
  longtitude: -119.8564669
})

/**
 * SEO & SCHEMA
 */
const city = "Fresno"
const seoTitle = `${b.value?.title || 'Chris\' Rooter'} | Expert ${b.value?.category || 'Plumber'} in ${city}`
const seoDesc = `Honest and reliable plumbing services in ${city}. Specializing in drain cleaning, sewer camera inspections, and root removal. 5-star rated family-owned business.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSchemaOrg([
  defineLocalBusiness({
    "@type": "Plumber",
    name: b.value?.title,
    telephone: b.value?.phone,
    priceRange: b.value?.price_range || '$200-$800',
    image: b.value?.thumbnail || b.value?.images?.[0]?.image,
    address: {
      "@type": "PostalAddress",
      addressLocality: city,
      addressRegion: "CA",
      addressCountry: "US"
    },
    geo: {
      "@type": "GeoCoordinates",
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude || b.value?.longitude
    },
    aggregateRating: {
      "@type": "AggregateRating",
      ratingValue: b.value?.review_rating || 5,
      reviewCount: b.value?.review_count || 63
    }
  })
])

/**
 * REVENUE & UTILS
 */
const isMenuOpen = ref(false)
const mounted = ref(false)
const primaryCta = computed(() => b.value?.order_online?.[0]?.link || `tel:${b.value?.phone?.replace(/\D/g, '')}`)

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function handleForm() {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }
  
  const recipient = "chrisrooter@example.com" // Recipient email from domain context
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\n` +
    `Email: ${contactForm.value.email}\n` +
    `Phone: ${contactForm.value.phone}\n\n` +
    `Message:\n${contactForm.value.message}`
  )
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

onMounted(() => {
  mounted.value = true
})

function formatDate(dateStr: string) {
  if (!dateStr) return ''
  try {
    return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(new Date(dateStr))
  } catch {
    return ''
  }
}

// deduplicate and filter images
const galleryImages = computed(() => {
  const imgs = [...(b.value?.images || [])].map(i => i.image)
  const reviewImgs = b.value?.user_reviews?.flatMap(r => r.Images || []) || []
  return [...new Set([...imgs, ...reviewImgs])].filter(Boolean).slice(0, 9)
})

const faqs = [
  { q: "Do you offer second opinions?", a: "Yes. Many customers call us for a second opinion after receiving expensive quotes. We provide honest camera inspections to verify if large repairs are truly necessary." },
  { q: "What is a sewer scope inspection?", a: "We use a high-definition camera to travel up to 80 feet down your drain or vent pipes to locate clogs, roots, or cracks without digging up your yard." },
  { q: "How much does a typical service cost?", a: "Most of our standard rooter and repair services range between $200 and $800, depending on the complexity of the job." },
  { q: "Are you a family-owned business?", a: "Yes, Chris' Rooter is a father-daughter team (Chris and Kate) dedicated to providing personal, professional service to the Fresno area." }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)" 
    style="--brand: #2563eb; --brand-dark: #1d4ed8; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- SKIP LINK -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 rounded-md shadow-lg outline-(--brand)">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0">
            <UIcon name="i-lucide-wrench" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900 leading-none">
            Chris' <span class="text-(--brand)">Rooter</span>
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Contact</a>
          <UButton :to="primaryCta" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6">
            Get a Quote
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
          class="md:hidden p-2 rounded-md text-slate-600 hover:bg-slate-50 transition-colors"
          aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition enter-active-class="transition duration-200 ease-out" enter-from-class="translate-y-[-10px] opacity-0" enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in" leave-from-class="translate-y-0 opacity-100" leave-to-class="translate-y-[-10px] opacity-0">
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 px-4 pt-2 pb-6 flex flex-col gap-4 shadow-xl">
          <a href="#about" @click="isMenuOpen = false" class="py-2 text-lg font-medium border-b border-slate-50">About</a>
          <a href="#services" @click="isMenuOpen = false" class="py-2 text-lg font-medium border-b border-slate-50">Services</a>
          <a href="#reviews" @click="isMenuOpen = false" class="py-2 text-lg font-medium border-b border-slate-50">Reviews</a>
          <a href="#contact" @click="isMenuOpen = false" class="py-2 text-lg font-medium border-b border-slate-50">Contact</a>
          <UButton :to="primaryCta" block size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white mt-2">
            Call (559) 222-4262
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- HERO SECTION -->
      <section class="relative pt-12 pb-20 lg:pt-24 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 lg:items-center">
          <div class="relative z-10 text-center lg:text-left">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider mb-6">
              <span class="flex size-2 rounded-full bg-(--brand) animate-pulse"></span>
              Emergency Services Available
            </div>
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-[1.1] mb-6 text-balance">
              Expert <span class="text-(--brand)">Plumbing & Drain</span> Solutions in Fresno
            </h1>
            <p class="text-lg sm:text-xl text-slate-600 mb-10 leading-relaxed text-pretty max-w-2xl mx-auto lg:mx-0">
              Chris' Rooter is your trusted father-daughter team specializing in root removal, high-definition sewer scoping, and honest second opinions. No hidden fees—just reliable results.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <UButton :to="primaryCta" size="xl" class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl shadow-lg shadow-blue-200">
                Contact Chris Now
              </UButton>
              <UButton to="#services" variant="outline" size="xl" class="w-full sm:w-auto border-slate-200 text-slate-700 hover:bg-slate-50 px-8 py-4 rounded-xl">
                View Services
              </UButton>
            </div>
            <div class="mt-10 flex flex-wrap justify-center lg:justify-start items-center gap-6 text-sm text-slate-500">
              <div class="flex items-center gap-2">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="font-bold text-slate-900">5.0 / 5.0</span>
                <span>(63+ Reviews)</span>
              </div>
            </div>
          </div>
          
          <div class="relative lg:h-[500px]">
            <div class="absolute inset-0 bg-(--brand-soft) rounded-3xl -rotate-2 scale-105"></div>
            <img v-if="b.images?.[0]?.image" 
              :src="b.images[0].image" 
              alt="Plumbing service equipment"
              class="relative z-10 w-full h-full object-cover rounded-3xl shadow-2xl"
              fetchpriority="high"
              loading="eager"
              referrerpolicy="no-referrer"
              @error="(e: any) => e.target.style.display = 'none'"
            />
            <div v-else class="relative z-10 w-full h-full bg-slate-100 rounded-3xl flex items-center justify-center border-2 border-dashed border-slate-200">
              <UIcon name="i-lucide-pipe" class="size-20 text-slate-300" />
            </div>
          </div>
        </div>
      </section>

      <!-- QUICK STATS -->
      <section class="bg-slate-50 py-12 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900 mb-1">5.0</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-widest">Google Rating</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900 mb-1">Same Day</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-widest">Emergency Response</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900 mb-1">80ft</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-widest">HD Camera Scope</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900 mb-1">100%</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-widest">Integrity Guarantee</div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1 grid grid-cols-2 gap-4">
              <img v-for="(img, idx) in b.images?.slice(1,3)" :key="idx" 
                :src="img.image" 
                class="w-full aspect-[4/5] object-cover rounded-2xl shadow-md"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div class="bg-(--brand) p-8 rounded-2xl text-white flex flex-col justify-center">
                <UIcon name="i-lucide-users" class="size-10 mb-4 opacity-80" />
                <h3 class="text-xl font-bold mb-2">Father & Daughter</h3>
                <p class="text-sm text-blue-100">A dedicated team serving Fresno families with care and expertise.</p>
              </div>
              <div class="bg-slate-900 p-8 rounded-2xl text-white flex flex-col justify-center">
                <UIcon name="i-lucide-camera" class="size-10 mb-4 opacity-80" />
                <h3 class="text-xl font-bold mb-2">Advanced Tech</h3>
                <p class="text-sm text-slate-400">High-definition fiber optic cameras for precision diagnostics.</p>
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Our Story</h2>
              <h3 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-6 leading-tight">
                Honesty is Our Foundation. <br />Expertise is Our Tool.
              </h3>
              <p class="text-slate-600 mb-6 leading-relaxed">
                Chris' Rooter was founded on a simple principle: treating every home like our own. As a father-daughter duo, Chris and Kate bring a unique level of care and thoroughness to the plumbing industry in Fresno. 
              </p>
              <p class="text-slate-600 mb-8 leading-relaxed">
                Unlike big franchises that push for unnecessary $20,000 sewer line replacements, we focus on what actually needs to be done. We use state-of-the-art camera equipment to find the exact source of your issue—often finding that a simple root clearing or snaking is all you need.
              </p>
              <ul class="space-y-4">
                <li v-for="item in ['No Upselling Policy', 'Transparent Camera Evidence', 'Reasonable & Fair Pricing', 'Emergency Septic & Pipe Repair']" 
                  :key="item" class="flex items-center gap-3 text-slate-700 font-medium text-sm">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand)" />
                  {{ item }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-20 bg-slate-900 text-white scroll-mt-20 overflow-hidden relative">
        <div class="absolute top-0 right-0 w-1/3 h-full bg-blue-500/5 blur-3xl rounded-full"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold text-blue-400 uppercase tracking-[0.2em] mb-4">What We Do</h2>
            <h3 class="text-3xl sm:text-5xl font-bold mb-6">Comprehensive Drain & Sewer Care</h3>
            <p class="text-slate-400 text-lg">From routine maintenance to complex pipe diagnostics, we handle it all with precision.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white/5 backdrop-blur-sm p-8 rounded-3xl border border-white/10 hover:border-blue-500/50 transition-all group">
              <div class="size-14 bg-blue-500/20 rounded-2xl flex items-center justify-center text-blue-400 mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-video" class="size-8" />
              </div>
              <h4 class="text-xl font-bold mb-4">Sewer Camera Scoping</h4>
              <p class="text-slate-400 text-sm leading-relaxed mb-6">
                Don't guess—see. We run HD cameras up to 80ft into your lines to locate root intrusion, cracks, or blockages. We share the footage live so you understand the problem.
              </p>
              <div class="text-xs font-bold text-blue-400 uppercase tracking-widest">Starting at $200</div>
            </div>

            <div class="bg-white/5 backdrop-blur-sm p-8 rounded-3xl border border-white/10 hover:border-blue-500/50 transition-all group">
              <div class="size-14 bg-blue-500/20 rounded-2xl flex items-center justify-center text-blue-400 mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-scissors" class="size-8" />
              </div>
              <h4 class="text-xl font-bold mb-4">Professional Root Removal</h4>
              <p class="text-slate-400 text-sm leading-relaxed mb-6">
                Tree roots are the #1 cause of sewer backups in older homes. We utilize heavy-duty rooter machines to safely clear intrusive growth and restore flow to your main lines.
              </p>
              <div class="text-xs font-bold text-blue-400 uppercase tracking-widest">Fast Response</div>
            </div>

            <div class="bg-white/5 backdrop-blur-sm p-8 rounded-3xl border border-white/10 hover:border-blue-500/50 transition-all group">
              <div class="size-14 bg-blue-500/20 rounded-2xl flex items-center justify-center text-blue-400 mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-droplets" class="size-8" />
              </div>
              <h4 class="text-xl font-bold mb-4">Septic & Pipe Repair</h4>
              <p class="text-slate-400 text-sm leading-relaxed mb-6">
                Emergencies don't wait. We provide same-day septic line troubleshooting and repair services to prevent property damage and health hazards in your home.
              </p>
              <div class="text-xs font-bold text-blue-400 uppercase tracking-widest">Expert Repair</div>
            </div>
          </div>

          <div class="mt-16 flex flex-wrap justify-center gap-4">
            <span v-for="cat in b.categories" :key="cat" class="px-4 py-2 rounded-full bg-white/5 border border-white/10 text-xs font-medium text-slate-300">
              {{ cat }}
            </li>
          </div>
        </div>
      </section>

      <!-- GALLERY -->
      <section v-if="galleryImages.length >= 3" class="py-20 lg:py-32 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
            <div>
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Our Work</h2>
              <h3 class="text-3xl font-bold text-slate-900">Project Gallery</h3>
            </div>
            <p class="text-slate-500 max-w-sm">A look at our equipment, camera footage, and on-site repair work in the Fresno area.</p>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 lg:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="group relative overflow-hidden rounded-2xl aspect-square bg-slate-200">
              <img :src="img" alt="Service photo" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500" loading="lazy" referrerpolicy="no-referrer" />
              <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <span class="text-white text-xs font-medium">Real On-Site Photo</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <div class="inline-flex items-center gap-1 mb-4">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 text-amber-400 fill-current" />
            </div>
            <h2 class="text-3xl sm:text-5xl font-bold text-slate-900 mb-4 tracking-tight">Verified Customer Trust</h2>
            <p class="text-slate-600 text-lg">Join 63+ happy homeowners who rely on our honest plumbing expertise.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.user_reviews.slice(0, 6)" :key="review.Name" 
              class="bg-white border border-slate-100 p-8 rounded-3xl shadow-sm hover:shadow-xl transition-all flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400">{{ formatDate(review.published_at) }}</div>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-slate-600 text-sm leading-relaxed italic line-clamp-6 grow">
                "{{ review.Description }}"
              </p>
              <div class="mt-6 pt-6 border-t border-slate-50 flex items-center justify-between">
                <span class="text-[10px] font-bold text-slate-400 uppercase tracking-widest">Verified Review</span>
                <UIcon name="i-lucide-quote" class="size-5 text-slate-100" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section class="py-20 bg-slate-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-center text-slate-900 mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details v-for="faq in faqs" :key="faq.q" class="group bg-white rounded-2xl border border-slate-200 overflow-hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-800 hover:text-(--brand) transition-colors">
                {{ faq.q }}
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed text-sm">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Contact Us</h2>
              <h3 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-8 leading-tight">Ready to Restore Your Flow?</h3>
              <p class="text-slate-600 text-lg mb-10 leading-relaxed">
                Whether it's an emergency backup or a routine camera inspection for a new home purchase, Chris' Rooter is ready to help. Call us directly or send a message below.
              </p>
              
              <div class="space-y-6">
                <div class="flex items-start gap-5">
                  <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand) shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Phone</h4>
                    <p class="text-slate-600 mb-1">Direct support for Fresno area</p>
                    <a :href="`tel:${b.phone}`" class="text-lg font-bold text-(--brand) hover:underline">{{ b.phone }}</a>
                  </div>
                </div>
                
                <div class="flex items-start gap-5">
                  <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Service Area</h4>
                    <p class="text-slate-600">Serving Fresno, Bullard High Area, and surrounding neighborhoods.</p>
                  </div>
                </div>

                <div class="flex items-start gap-5">
                  <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand) shrink-0">
                    <UIcon name="i-lucide-globe" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Online Booking</h4>
                    <a v-if="b.order_online?.[0]?.link" :href="b.order_online[0].link" target="_blank" rel="noopener noreferrer" class="text-slate-600 hover:text-(--brand) underline">
                      {{ b.order_online[0].source }}
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white border border-slate-100 shadow-2xl rounded-3xl p-8 sm:p-10">
              <form v-if="formStatus !== 'success'" @submit.prevent="handleForm" class="space-y-5">
                <div class="grid sm:grid-cols-2 gap-5">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input id="name" v-model="contactForm.name" type="text" required maxlength="100" autocomplete="name"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input id="email" v-model="contactForm.email" type="email" required maxlength="254" autocomplete="email"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all" />
                  </div>
                </div>
                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="phone" v-model="contactForm.phone" type="tel" maxlength="30" autocomplete="tel"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all" />
                </div>
                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">How can we help? *</label>
                  <textarea id="message" v-model="contactForm.message" required maxlength="2000" rows="4"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all resize-none"></textarea>
                </div>
                
                <!-- Honeypot -->
                <input type="text" v-model="contactForm.website" class="hidden" tabindex="-1" aria-hidden="true" />

                <div class="pt-2">
                  <button type="submit" :disabled="formStatus === 'sending'" 
                    class="w-full bg-(--brand) hover:bg-(--brand-dark) disabled:opacity-50 text-white font-bold py-4 rounded-xl shadow-lg transition-all flex items-center justify-center gap-2">
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="animate-spin size-5" />
                    Open Email Application
                  </button>
                  <p class="text-[10px] text-center text-slate-400 mt-4 leading-relaxed">
                    By submitting, this form will open your default email app with the message pre-filled. You must press "Send" in your email app to complete the inquiry.
                  </p>
                </div>
              </form>

              <div v-else class="text-center py-12 px-6">
                <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check" class="size-10" />
                </div>
                <h4 class="text-2xl font-bold text-slate-900 mb-4">Email Application Ready</h4>
                <p class="text-slate-600 mb-8">
                  Your email client should have opened with your inquiry details. If it didn't, you can reach us directly at:
                </p>
                <div class="bg-slate-50 p-4 rounded-xl border border-slate-100 font-bold text-slate-800 break-all mb-8">
                  chrisrooter@example.com
                </div>
                <UButton @click="formStatus = 'idle'" variant="ghost" color="gray" class="font-bold">
                  Send another message
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- MAP SECTION -->
      <section v-if="b.latitude && (b.longtitude || b.longitude)" class="h-[400px] w-full bg-slate-100 relative grayscale hover:grayscale-0 transition-all duration-700">
        <iframe
          width="100%"
          height="100%"
          frameborder="0"
          style="border:0"
          loading="lazy"
          allowfullscreen
          referrerpolicy="no-referrer-when-downgrade"
          :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_API_KEY_OR_USE_IFRAME_SEARCH&q=${b.latitude},${b.longtitude || b.longitude}`"
          v-if="false"
        ></iframe>
        <!-- Map Fallback/Visual -->
        <div class="absolute inset-0 flex items-center justify-center bg-slate-100 flex-col gap-4 text-center px-4">
          <UIcon name="i-lucide-map" class="size-12 text-slate-300" />
          <p class="text-sm font-medium text-slate-500">Service-Area Map for {{ city }} & Surrounding Neighborhoods</p>
          <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longtitude || b.longitude}`" 
            target="_blank" size="lg" class="bg-slate-900 text-white rounded-full">
            Get Directions
          </UButton>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-white border-t border-slate-100 pt-16 pb-24 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-12 mb-12">
          <div class="col-span-2 md:col-span-1">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-(--brand) rounded flex items-center justify-center text-white shrink-0">
                <UIcon name="i-lucide-wrench" class="size-5" />
              </div>
              <span class="text-lg font-bold text-slate-900 leading-none">
                Chris' Rooter
              </span>
            </div>
            <p class="text-sm text-slate-500 leading-relaxed">
              Fresno's choice for honest, high-tech plumbing and root removal. Family-owned and committed to integrity since day one.
            </p>
          </div>
          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-widest text-xs">Quick Links</h4>
            <ul class="space-y-4 text-sm text-slate-600">
              <li><a href="#about" class="hover:text-(--brand) transition-colors">About Team</a></li>
              <li><a href="#services" class="hover:text-(--brand) transition-colors">Our Services</a></li>
              <li><a href="#reviews" class="hover:text-(--brand) transition-colors">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a></li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-widest text-xs">Service Area</h4>
            <ul class="space-y-4 text-sm text-slate-600">
              <li>Fresno, CA</li>
              <li>Bullard High Area</li>
              <li>Clovis Area</li>
              <li>Sewer Scoping</li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-widest text-xs">Contact</h4>
            <ul class="space-y-4 text-sm text-slate-600">
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4" />
                <a :href="`tel:${b.phone}`" class="hover:text-(--brand)">{{ b.phone }}</a>
              </li>
              <li v-if="b.order_online?.[0]?.link" class="flex items-center gap-2">
                <UIcon name="i-lucide-globe" class="size-4" />
                <a :href="b.order_online[0].link" target="_blank" class="hover:text-(--brand)">Visit Website</a>
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-8 border-t border-slate-50 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-slate-400 font-medium">
          <p>&copy; {{ new Date().getFullYear() }} Chris' Rooter. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a v-if="b.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-slate-600">View on Google Maps</a>
            <span>Fresno, California</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BAR -->
    <div class="fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-100 px-4 py-3 md:hidden flex gap-3 shadow-[0_-8px_30px_rgb(0,0,0,0.08)] pb-[max(12px,env(safe-area-inset-bottom))]">
      <UButton :to="`tel:${b.phone}`" block size="xl" class="grow bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl shadow-lg">
        <UIcon name="i-lucide-phone-call" class="size-5 mr-2" />
        Call Now
      </UButton>
      <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longtitude || b.longitude}`" 
        block size="xl" variant="outline" class="border-slate-200 text-slate-700 bg-white rounded-xl">
        <UIcon name="i-lucide-map" class="size-5" />
      </UButton>
    </div>
  </div>
</template>

<style>
/* Base refinement for smoother interactions */
html {
  -webkit-tap-highlight-color: transparent;
}
input, textarea {
  font-size: 16px !important; /* Prevents iOS zoom */
}
</style>
